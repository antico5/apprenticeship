# Closures — a function that remembers where it was born

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 4: Functions & closures · reading time ~30–40 min · run every example.*

At the end of the last section you were left holding a genuinely strange fact. You wrote a `multiplier(2)` that returned a function, and even after `multiplier` had *finished and returned* — its parameter `factor` supposedly gone — the returned function still knew `factor` was `2`. That's not a quirk of that one example. It's a fundamental property of how JavaScript functions work, it has a name — **closure** — and it is the mechanism that half of professional JS quietly runs on: private state, function factories, React's `useState`, event handlers that remember context, module patterns. If you deeply understand exactly one thing from this whole chapter, make it this section. It rewards slow, hands-on reading; run every snippet.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is a closure, in one sentence?
2. What does it mean for a function to "capture" a variable — and does it capture the value, or the variable itself?
3. How do closures let you build **private state** that nothing outside the function can touch?
4. Where do closures already show up in code you've written or seen?
5. What is the classic closure-in-a-loop bug, and why does `let` fix it while `var` doesn't?

---

## The one-sentence definition, then the proof

> **What actually is a closure?**

A **closure** is a function bundled together with the variables that were in scope where it was *defined*. Less formally: a function remembers its birthplace. When you create a function inside another function, the inner function can see the outer function's variables (that's ordinary **lexical scope**, from chapter 3 — inner scopes see outer scopes). The closure part is that this access **survives even after the outer function has returned**. The inner function keeps its connection to those variables alive for as long as the inner function itself exists.

Here's the smallest proof, and it's worth running before you read the explanation:

```js
function makeGreeter(greeting) {
  return (name) => `${greeting}, ${name}!`;
}

const sayHi = makeGreeter("Hi");
const sayHola = makeGreeter("Hola");

sayHi("Ada");   // "Hi, Ada!"
sayHola("Ada"); // "Hola, Ada!"
```

`makeGreeter("Hi")` ran, created an arrow function, returned it, and finished — `greeting` should be gone. But `sayHi` still knows `greeting` is `"Hi"`, and `sayHola` independently knows its `greeting` is `"Hola"`. Each returned function **closed over** its own `greeting`. That's a closure, and you've now built one on purpose.

---

## A counter: closures hold *mutable* state

> **A greeter only *reads* the captured variable. Can a closure also *change* one — and remember the change between calls?**

Yes, and this is where closures stop being a curiosity and become a tool. Consider a counter:

```js
function makeCounter() {
  let count = 0;          // a variable local to makeCounter
  return () => {
    count = count + 1;    // the returned function reads AND writes it
    return count;
  };
}

const next = makeCounter();
next(); // 1
next(); // 2
next(); // 3
```

Trace it slowly. `makeCounter()` runs, creates `count = 0`, builds an arrow that touches `count`, and returns that arrow into `next`. `makeCounter` has now *finished* — normally `count` would be discarded. But the returned arrow closed over `count`, so it stays alive. Each time you call `next()`, it's the *same* `count` being incremented — `1`, then `2`, then `3`. The state persists between calls, held entirely inside the closure, with no global variable and no object.

Now the property that makes closures independent — call the factory twice:

```js
const a = makeCounter();
const b = makeCounter();

a(); // 1
a(); // 2
b(); // 1   ← b has its OWN count, untouched by a
a(); // 3
```

`a` and `b` do not share a counter. **Every call to `makeCounter` creates a brand-new scope with a brand-new `count`, and the closure it returns is tied to *that* scope.** This is the single most important thing to internalize about closures: the outer function is a *factory of independent little worlds*. Two counters, two multipliers, two accounts (next) — each carries its own private variables. That independence is exactly what made `double` and `triple` in the last section not interfere with each other.

---

## Capture the *variable*, not a snapshot of its value

> **When a closure "remembers" a variable, does it freeze the value at capture time, or track the live variable?**

The live variable — this is a distinction that trips people, and the counter already proved it. If a closure captured the *value* of `count` at the moment it was created, `next()` would return `0` forever, because `count` was `0` when the arrow was built. Instead it returns `1, 2, 3` — the closure sees the *current* value of `count` each time, and can change it. A closure captures a **binding** (the variable itself, a live reference), not a snapshot.

Hold onto that sentence. It's the good news for the counter (state that updates), and it's the entire cause of the loop bug at the end of this section (all closures sharing one live variable). Same mechanism, once helpful and once treacherous.

---

## Private state without a class

> **In Java, `private` kept a field unreachable from outside the object. JS has no `private` keyword here yet — can I still hide state?**

Closures were the original answer, years before JS had classes at all. Because the only way to reach a closed-over variable is *through the functions that closed over it*, anything you don't expose is genuinely unreachable from outside:

```js
function makeAccount(initial) {
  let balance = initial; // private — no outside code can name this

  return {
    deposit(amount) { balance += amount; return balance; },
    withdraw(amount) {
      if (amount > balance) throw new Error("Insufficient funds");
      balance -= amount;
      return balance;
    },
    getBalance() { return balance; },
  };
}

const acct = makeAccount(100);
acct.deposit(50);   // 150
acct.withdraw(30);  // 120
acct.getBalance();  // 120

acct.balance;       // undefined  ← there is no such property to read
acct.balance = 0;   // sets a useless new property; the REAL balance is untouched
acct.getBalance();  // 120  ← proof: your assignment did nothing
```

`balance` is truly private. It isn't a property of the returned object — it's a variable trapped inside the closure, reachable *only* through `deposit`, `withdraw`, and `getBalance`. Outside code cannot read it, cannot corrupt it, cannot even name it. This is **encapsulation** — the exact idea from your Java OOP training — achieved with a closure instead of a keyword. (Chapter 7 will show you the modern class-with-`#private` version, which reads more like the Java you know. Both exist; closures came first and are still everywhere in real code.) Notice too that the three methods all close over the *same* `balance` — a closure can be shared by several functions born in the same scope, and they cooperate on that one private variable.

---

## Where you've already been using closures

> **Is this an exotic technique I'll rarely need, or is it hiding in ordinary code?**

It's hiding in almost everything — you've been writing closures without the word. Any time a function uses a variable from the scope around it, that's a closure:

```js
function setupButton(label) {
  button.addEventListener("click", () => {
    console.log(`You clicked ${label}`); // closes over `label`
  });
}
```

The click handler runs *much later*, long after `setupButton` returned — yet it still knows `label`, because it closed over it. That's how event handlers "remember" context. The same shape appears in a delayed callback (`setTimeout(() => console.log(userId), 1000)` closes over `userId`), and in data handling (`fetch(url).then((data) => render(userId, data))` closes over `userId` so the response knows which user it was for). And when you reach React (Layer 5), the fundamental `useState` hook *is* closures — the setter and the current value are captured per render. You don't need to understand React now; just register that the thing powering it is the thing on this page. Once you can see closures, you'll spot them a dozen times a day.

---

## The classic gotcha: closures in a loop

> **Here's the bug every JS developer hits once. This loop looks like it should log `0`, `1`, `2`. It logs `3`, `3`, `3`. Why?**

```js
const fns = [];
for (var i = 0; i < 3; i++) {
  fns.push(() => console.log(i));
}
fns[0](); // 3   (expected 0)
fns[1](); // 3   (expected 1)
fns[2](); // 3   (expected 2)
```

Everything you just learned explains this exactly. Recall two facts: with `var`, there is **one single `i`** for the entire loop — `var` is function-scoped, not block-scoped (chapter 3), so all three iterations share the very same variable. And closures capture the **variable, not a snapshot**. So all three arrows closed over the *same one* `i`. The loop runs to completion — incrementing that shared `i` up to `3` (the value that ended the loop) — and only *then* do you call the functions. Each one reads the current value of the `i` it captured, which is now `3`. Three closures, one variable, one final value.

The fix is a one-word change, and it's the concrete reason chapter 3 made such a fuss about `let` versus `var`:

```js
const fns = [];
for (let i = 0; i < 3; i++) {   // let instead of var
  fns.push(() => console.log(i));
}
fns[0](); // 0
fns[1](); // 1
fns[2](); // 2
```

With `let`, the language creates a **fresh `i` for every iteration** of the loop — three separate variables, `0`, `1`, and `2`, each in its own block scope. Each arrow closes over its *own* `i`, so each remembers a different value. Nothing else changed. This is the single most-cited JavaScript interview bug, and now it isn't trivia to you — it's the direct, predictable consequence of two things you understand: `var`'s scoping and closures capturing live variables. The `let`/`var` distinction from chapter 3 wasn't pedantry; *this* is what it was for.

---

## The mental model to keep

> **A closure is a function plus the living scope it was born in.** An inner function can see its outer function's variables (lexical scope), and it keeps that access alive even after the outer function returns. Calling the outer function again mints a *new* scope and a *new* closure — which is why each counter, greeter, and account is independent. Closures capture the **variable itself**, not a frozen copy of its value: that's what lets a counter accumulate and an account hold truly private, unreachable state (encapsulation without a class) — and it's also why every closure made in a `var` loop shares one final value, the bug that block-scoped `let` (a fresh binding per iteration) quietly retired.

---

## Exercises — show me

Run each in Node. For the buggy ones, *predict the wrong output first*, watch it happen, then fix it.

1. **(Q1, Q2)** Build `makeCounter()` and a `next` from it; call `next()` three times and show me `1, 2, 3`. Then create a *second* counter and interleave calls to prove the two don't share state. One sentence: what is the counter "remembering," and where does it live?
2. **(Q2)** In one sentence, using your counter as evidence, explain why we say a closure captures the *variable* and not a snapshot of its value — and predict what `next()` would return on every call if the opposite were true.
3. **(Q3)** Build `makeAccount(100)`. Deposit, withdraw, and read the balance through its methods. Then *try* to read or overwrite the balance directly from outside (`acct.balance`) and show me it has no effect on the real balance. Explain in one line why it's unreachable, and connect it to the word "encapsulation" from your Java background.
4. **(Q5)** Reproduce the `var` loop bug: build three functions in a `for (var i …)` loop that each log `i`, and show me they all log `3`. Then change one word to fix it and show me `0, 1, 2`. State precisely why the fix works, in terms of *how many* `i` variables exist in each version.
5. **(Q4)** Write a tiny `once(fn)` that returns a new function which runs `fn` the first time it's called and then does nothing (returns `undefined`) on every later call. (Hint: close over a boolean flag.) Prove it by wrapping a function that `console.log`s, and calling the wrapped version three times — it should log only once. Point at the captured variable that makes it work.
