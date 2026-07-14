# Defining functions — three ways, and why the choice isn't cosmetic

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 4: Functions & closures · reading time ~25–35 min · run every example.*

In Java there was one way to make a piece of reusable behavior: you wrote a method inside a class, with a return type, and that was that. JavaScript gives you **three** syntaxes for defining a function, and a beginner's instinct — "these are just style choices, pick whichever looks nice" — is wrong in ways that will bite you. One of the three can be called on a line *above* where it's defined. One of them silently returns `undefined` if you add a pair of braces in the wrong place. And one of them quietly refuses to bring its own `this` (the whole reason section 5 exists). Getting these straight now means the rest of the chapter — and every callback you ever write — reads cleanly instead of looking like three unrelated things.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the three ways to define a function, and what does each one look like?
2. What is hoisting, and why can you call a function *declaration* before the line that defines it — but not a function *expression*?
3. What does a function return when you never write the word `return`?
4. When can an arrow function skip the word `return`, and when are you forced to write it?
5. Given a new function to write, how do you decide which form to reach for?

---

## The declaration: the form that looks like Java

> **You've been calling functions since chapter 1. How do you make your own?**

The most familiar form is the **function declaration** — the `function` keyword, a name, a parameter list, a body:

```js
function add(a, b) {
  return a + b;
}

add(2, 3); // 5
```

Structurally this is your Java method minus the class wrapper and minus the types: no `public`, no `static`, no `int` on the parameters or the return. You give it a name (`add`), it takes inputs, and `return` hands a value back to whoever called it. Two things are worth stating plainly because JS is looser than Java about both.

**`return` does two jobs at once:** it produces the value *and* it stops the function immediately. Any code after a `return` that runs doesn't execute:

```js
function firstPositive(a, b) {
  if (a > 0) return a; // if this runs, the function is over
  return b;
}
```

**A function always returns something — even when you don't write `return`.** In Java a `void` method returns nothing and the compiler enforces it. In JS there is no `void`: a function with no `return` (or a bare `return;` with no value) hands back the special value `undefined`. This isn't an error, it's the rule:

```js
function logIt(x) {
  console.log(x);
}
const result = logIt("hi"); // logs "hi"
console.log(result);        // undefined  ← the function's return value
```

Keep that image: **every function call evaluates to a value**, and if the function didn't say what, that value is `undefined`. You'll rely on this constantly, and you'll also get bitten by it — a function that forgets to `return` looks like it "returns nothing," but downstream code receives `undefined` and fails a step later, far from the cause.

---

## Hoisting: why the declaration can be called before it exists

> **This runs and prints `5`. The call is on the line *above* the definition. How?**

```js
console.log(add(2, 3)); // 5  ← works, even though add is defined below

function add(a, b) {
  return a + b;
}
```

In most languages this would be a "symbol not found" error — you're using `add` before you defined it. In JS it works because of **hoisting**: before running your code, the engine scans the current scope and lifts every function *declaration* to the top, name and body and all. By the time your first line runs, `add` already fully exists. It's as if the whole `function add` block had been physically moved to the top of the scope.

This is a genuine, useful property of declarations — you can call a function near the top of a file and define it lower down where the details won't distract you. But it is **unique to declarations**. The moment you switch to the next two forms, the rule changes, and that difference is the single most common "why is this undefined / why did this throw" confusion for people new to JS.

---

## The function expression: a function as a value

> **If `add` can live in a variable, is a function… a value?**

Yes — and that idea is big enough to get its own section (section 3). For now, the mechanical consequence. A **function expression** creates a function and assigns it to a variable, exactly the way you'd assign a number:

```js
const add = function (a, b) {
  return a + b;
};

add(2, 3); // 5
```

The function on the right has no name of its own here (it's *anonymous*); the name you call it by, `add`, is just the `const` it's stored in. This looks almost identical to the declaration and behaves identically *once it exists*. The difference is **when** it exists.

Recall from chapter 3 that a `const` (or `let`) is hoisted only as a name in the **temporal dead zone** — it exists but you're forbidden to touch it until its line runs. A function expression inherits exactly that rule. So the trick that worked above now throws:

```js
console.log(add(2, 3)); // ReferenceError: Cannot access 'add' before initialization

const add = function (a, b) {
  return a + b;
};
```

Nothing was hoisted but the *name*; the *function* isn't assigned until the engine reaches that line. Call it earlier and you're reaching into the dead zone. This is the payoff of chapter 3's TDZ lesson: it wasn't trivia about variables, it's why one function form is callable early and the other isn't. (For the record: the old `var` form of a function expression fails differently — it hoists as `undefined`, so an early call throws `TypeError: add is not a function` instead. Same lesson, uglier error. You'll write neither `var` nor bare function expressions much, but you'll *read* them in older code.)

---

## Arrow functions: less ceremony, and one quiet difference

> **Modern JS is full of `=>`. What is it, and why did the language add a third way?**

The **arrow function** is the form you'll write most. It's a function expression with the `function` keyword removed and a `=>` (the "fat arrow") inserted between the parameters and the body:

```js
const add = (a, b) => {
  return a + b;
};
```

That's the fully-spelled-out version, and it behaves like the expression above (not hoisted, born on its line). But arrows earn their keep through two shorthands you'll see everywhere.

**Implicit return.** If the body is a *single expression*, drop the braces and the `return` — the expression's value is returned automatically:

```js
const add = (a, b) => a + b;        // returns a + b, no braces, no return
const double = (n) => n * 2;
const greet = (name) => `Hi, ${name}`;
```

The braceless form and the braced form say different things: `=> a + b` **returns** `a + b`; `=> { a + b; }` runs `a + b` as a statement and, because there's no `return` inside those braces, hands back `undefined`. Adding braces "to be safe" is a real bug source — you turn a value-producing function into one that silently returns nothing:

```js
const double = (n) => { n * 2; }; // BUG: returns undefined, not n * 2
double(5); // undefined
```

**The object-literal trap.** Because `{` starts a *block*, you can't implicitly return an object literal directly — the engine reads the `{` as "here comes the function body," not "here comes an object." Wrap the object in parentheses to force it to be read as a value:

```js
const makeUser = (name) => { name: name };   // BROKEN — {} is read as a body
const makeUser = (name) => ({ name: name }); // correct — () forces an expression
makeUser("Ada"); // { name: "Ada" }
```

**The parameter shorthands, so you can read real code:**

```js
() => 42          // zero params need the empty parens
(x) => x + 1      // one param
 x  => x + 1      // one param — parens optional (you'll see both; pick one and be consistent)
(a, b) => a + b   // two or more params always need parens
```

And the quiet difference the section opener promised: an arrow function **does not bind its own `this`** (nor its own `arguments`, which section 2 covers). It's not just shorter syntax — it deliberately borrows `this` from the surrounding scope. That sounds like a downgrade and is in fact the feature that makes arrows the correct default for callbacks; the entire payoff is section 5. For now, just file the fact: *arrows drop their own `this` on purpose.*

---

## So which one do you reach for?

> **Three forms, similar-looking. What's the actual decision rule?**

You don't agonize over this in practice; a couple of habits cover almost everything.

- **Arrow functions** for short helpers and — above all — **callbacks** (the functions you hand to `map`, `forEach`, `setTimeout`, event listeners; chapters 6 and 8). They're compact and they inherit `this` correctly, which is exactly what a callback wants.
- **Function declarations** for the named, top-level functions of a module — the handful of "real" operations a file exposes. They read well, they hoist (so call-order in the file doesn't constrain you), and their name shows up in stack traces when something throws, which anonymous arrows can obscure.
- **Function expressions** (the `const x = function …` form) you'll write rarely; mostly you'll *read* them in older code. Recognize them, don't reach for them.

That's the working answer. The three forms aren't a personality quiz — they're a hoisting rule (declarations are callable early; the other two aren't), a `return` rule (arrows can imply it, and mis-brace it away), and a `this` rule (arrows opt out). Hold those three axes and the choice is mechanical.

---

## The mental model to keep

> **A function is a named-or-unnamed block of behavior that takes inputs and evaluates to exactly one output — `undefined` if you never said otherwise.** A *declaration* is hoisted whole, so it's callable above its own line; an *expression* and an *arrow* are values born on the line they're written, so calling them early hits chapter 3's temporal dead zone. Arrows add two shorthands — implicit return (one expression, no braces, no `return`) and terse parameters — plus one deliberate omission: they don't carry their own `this`. Braces on an arrow turn implicit return off; an object literal after `=>` needs parentheses to be seen as a value at all.

---

## Exercises — show me

Run each in Node (`node scratch.js`, or paste into the `node` REPL) and read the output aloud — the point is to *predict* it first, then confirm.

1. **(Q1)** Write `add(a, b)` three ways in one file — a declaration, a function expression, and an arrow — each returning `a + b`. Call all three and show me they print the same `5`. One sentence: what's actually different between them?
2. **(Q2)** Put a call to the *declaration* on the very first line of a file, with its `function` definition below it — show me it prints. Now do the same with the arrow/`const` version and show me the error. Read me the error name and explain, in terms of chapter 3, why the two behave differently.
3. **(Q3)** Write a function that only does `console.log(x)` and never uses `return`. Capture its result in a variable and log *that*. Tell me what value you got and where it came from.
4. **(Q4)** Write `double = (n) => n * 2` with implicit return; confirm `double(5)` is `10`. Now add braces around the body *without* adding `return` and show me what `double(5)` becomes. Then write a `makeUser(name)` arrow that returns the object `{ name }` — get the parentheses right — and prove it returns an object, not `undefined`.
5. **(Q5)** Take this callback and rewrite it from a full `function` expression into the shortest correct arrow: `[1, 2, 3].map(function (n) { return n * n; })`. Show me both versions produce `[1, 4, 9]`, and say which form you'd commit and why.
