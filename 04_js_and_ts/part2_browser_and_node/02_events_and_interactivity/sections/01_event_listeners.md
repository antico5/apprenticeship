*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 2: Events & interactivity · reading time ~25–35 min · build every example in a real page.*

# Event listeners — the browser calls you back

In chapter 1 you reached into the page and changed it: `element.textContent = "…"`, `element.classList.add("…")`, `document.createElement(…)`. Powerful — but notice *when* those changes happened. They happened the instant your script ran, top to bottom, once, at page load. You were the only actor. The user sat there and watched a page that had already finished moving.

Interactivity is the page moving *because the user did something*. They click, they type, they submit — and your code runs *in response*. The browser is watching for those somethings; it just needs you to say which ones you care about and what to do when they happen. That handshake is `addEventListener`, and it is, without exaggeration, the single most-used line of front-end JavaScript there is.

---

## Questions you'll be able to answer

Read with these in mind. By the end you should be able to answer each one in your own words — and in the exercises, prove it in a served page.

1. What is an event, and how do you run code when one happens?
2. What does the browser hand your handler in the event object?
3. What are the everyday events — `click`, `input`, `change`, `submit`, `keydown` — and how do they differ?
4. Why is a handler *just a function* (a callback from Part 1), and what does that buy you?
5. How do you stop listening, and why can't you remove an anonymous handler?
6. Inside a handler, what are `this` and `event.target` — and which should you reach for?

---

## What an event is, and how you listen for one

> **The browser is constantly detecting things — clicks, keypresses, scrolls, the page finishing loading. How does your code get told when one of them happens to the element it cares about?**

An **event** is the browser's announcement that *something happened* — a click on this button, a keystroke in that field, this form being submitted. You don't poll for them and you don't ask "did anyone click yet?" in a loop. Instead you **register interest** ahead of time: you tell the browser *"when a `click` happens on this element, run this function."* Then you let go. The browser watches; when the moment comes, it calls your function.

The line is always the same three pieces:

```js
const button = document.querySelector('#greet');   // 1. which element (chapter 1)

button.addEventListener('click', handleGreet);      // 2. which event   3. what to run
```

`addEventListener(type, handler)`: the **type** is a string naming the event (`'click'`, `'input'`, `'submit'` — no `on` prefix, no capitals), and the **handler** is a function the browser will call for you when that event fires on that element. You can attach as many listeners as you like — several to one element, the same handler to many elements — and they don't clobber each other the way the old `element.onclick = …` property did. `addEventListener` is the one you use.

Here's a complete, runnable example — put it in a served page with a `<button id="greet">` and a `<p id="out">`:

```js
const button = document.querySelector('#greet');
const out = document.querySelector('#out');
let count = 0;

function handleGreet() {
  count += 1;
  out.textContent = `You've clicked ${count} time(s).`;
}

button.addEventListener('click', handleGreet);
```

Click the button; the paragraph updates. Nothing you wrote *called* `handleGreet` — you handed it to the browser and the browser called it, once per click. That inversion is the whole idea, and it's worth saying plainly because it's the heart of the next point.

---

## The handler is a callback — Part 1, arriving

> **You never write `handleGreet()`. You write `handleGreet`, with no parentheses. Why — and what kind of function is this?**

Because you are not calling it. You are **handing it over**. `handleGreet()` (with parentheses) means *"call this function right now and give me its result"* — that would run it once, at registration time, which is exactly wrong. `handleGreet` (no parentheses) is the function *itself*, as a value, passed to the browser to be called *later*, *by the browser*, *each time the event fires*.

That's a **callback** — Part 1's higher-order-functions chapter, now doing its most important real job. Back then you passed a function to `array.map(…)` and `map` called it for you, once per element. Same shape here: you pass a function to `addEventListener` and the *browser* calls it for you, once per event. The pattern is identical; only the caller changed from a method you wrote to the browser's event machinery. This is why Part 1 spent time on functions-as-values before you ever touched a page — so that `addEventListener('click', handleGreet)` reads as *obvious* rather than magic.

You'll write handlers three ways, all callbacks:

```js
button.addEventListener('click', handleGreet);            // a named function (reusable, removable)
button.addEventListener('click', function () { /* … */ }); // an anonymous function expression
button.addEventListener('click', () => { /* … */ });       // an arrow function (most common inline)
```

The arrow form is what you'll reach for most inline — but hold the thought that it changes what `this` means, because that's the last section of this leaf.

---

## The event object — what the browser hands you

> **When the browser calls your handler, does it just say "a click happened," or does it tell you *which* click — where, on what, which key?**

It tells you everything. The browser calls your handler with **one argument**: the **event object**, a bundle of facts about what just happened. You receive it by naming a parameter — `event` by convention (often shortened to `e`, but spell it out while you're learning):

```js
button.addEventListener('click', (event) => {
  console.log(event.type);        // "click"
  console.log(event.target);      // the element that was clicked
  console.log(event.clientX, event.clientY); // pointer coordinates
  console.log(event.timeStamp);   // ms since the page loaded
});
```

Different events carry different facts. A keyboard event has no coordinates but does have the key:

```js
const field = document.querySelector('#search');

field.addEventListener('keydown', (event) => {
  console.log('key:', event.key);   // "a", "Enter", "Escape", "ArrowLeft", " " (space)
  console.log('code:', event.code); // physical key: "KeyA", "Enter", "Escape"
});
```

`event.key` is the character or named key produced (respects the user's layout and Shift); `event.code` is the physical key regardless of layout. For *"did they press Escape?"* you want `event.key === 'Escape'` — you'll use exactly that in the modal two leaves from now. The rule of thumb: whatever you need to know about *this specific* event, it's a property on the event object. When you don't know the name, log the whole object and read it in DevTools — the "inspect first" habit from Layer 3, applied to events.

---

## The events you'll actually use

> **There are dozens of event types. Which handful covers almost everything, and where do the sharp edges hide?**

Five carry most of the weight. The traps live in the differences between the two pairs that *look* interchangeable:

| Event | Fires when… | Lives on | Notes |
|---|---|---|---|
| `click` | the element is activated | any element | also fires on keyboard-activation of buttons/links — accessible by default |
| `input` | an input's value changes | form fields | fires on **every keystroke** / paste / each step — for *live* reactions |
| `change` | the value is **committed** | form fields | text fields: fires on **blur**; checkbox/radio/`select`: fires immediately |
| `submit` | a form is submitted | the `<form>` | Enter-in-a-field or a submit button — leaf 3's whole subject |
| `keydown` | a key goes down | focusable elements / `document` | `keyup` for release; `key`/`code` on the event |

The `input`-vs-`change` distinction is the one that bites beginners. Wire a text box with `input` and your handler runs on *every letter* — perfect for a live character counter or search-as-you-type. Wire the same box with `change` and your handler runs only when the user *leaves the field* — perfect for validating a completed value without nagging mid-word. Neither is "right"; they answer different questions. A quick demonstration worth building:

```js
const field = document.querySelector('#name');
const echo = document.querySelector('#echo');

field.addEventListener('input', (event) => {
  echo.textContent = event.target.value;   // updates as you type, letter by letter
});
```

Type your name and watch it mirror in real time. Swap `'input'` for `'change'` and the mirror only updates when you click away — same code, completely different feel. Feeling that difference in your own page is worth more than memorizing the table.

---

## Removing a listener — and the anonymous-handler trap

> **Sometimes you want to *stop* reacting — a one-time tutorial hint, a listener that should only work while a menu is open. How do you take a listener back off?**

With `removeEventListener(type, handler)` — the mirror image of adding one. But there's a catch that trips everyone once, and the reason is worth understanding rather than memorizing:

```js
function handleScroll() { /* … */ }

window.addEventListener('scroll', handleScroll);
// …later…
window.removeEventListener('scroll', handleScroll);   // ✅ removed — same function reference
```

That works because you passed the **exact same function** both times — `handleScroll` refers to one function value, and the browser matches on identity. Now the trap:

```js
button.addEventListener('click', () => console.log('hi'));
button.removeEventListener('click', () => console.log('hi'));   // ❌ does nothing
```

Those two arrow functions *look* identical, but they are **two different function objects** — you wrote the source twice, so JavaScript created two values. `removeEventListener` looks for the one you added, doesn't find it (you never kept a reference to it), and silently removes nothing. This is a direct consequence of Part 1's "functions are values, compared by identity": an anonymous handler is a value you threw away the instant you passed it, so you have no handle to remove it by. **If you might need to remove a listener, give the handler a name** (or store it in a variable) so a reference survives.

When you only need a listener to fire *once* and then vanish, you don't need `removeEventListener` at all — the options object does it for you:

```js
startButton.addEventListener('click', beginGame, { once: true });  // auto-removed after one call
```

---

## `this` versus `event.target` — where handlers point

> **Inside a handler, you often need "the element this listener is on" and "the element that was actually clicked." Those aren't always the same thing — how do you name each, reliably?**

Three references are in play inside a handler, and mixing them up is a classic source of "why is this undefined" bugs:

- **`event.currentTarget`** — the element the listener is *attached to*. Always. This is the stable one.
- **`event.target`** — the element the event *originated on* (what was actually clicked, which may be a child). You'll lean on this hard in the next leaf.
- **`this`** — historically, the element the listener is attached to (same as `currentTarget`) *— but only in a regular function*.

That last caveat is where Part 1 comes back to bite or bless you. In a **regular** `function` handler, `this` is bound to the element (`this === event.currentTarget`). In an **arrow** handler, it is not — arrows don't get their own `this`; they inherit it from the surrounding scope (Part 1's functions chapter). So:

```js
button.addEventListener('click', function (event) {
  console.log(this === event.currentTarget);  // true — regular function binds `this` to the element
});

button.addEventListener('click', (event) => {
  console.log(this === event.currentTarget);  // false — arrow kept the outer `this` (often the module/undefined)
  console.log(event.currentTarget);           // ✅ this always works, in any handler
});
```

The professional habit that sidesteps the whole question: **don't use `this` in event handlers. Use `event.currentTarget`** for "the element I attached to" and `event.target` for "the element that was hit." They mean the same thing in every kind of function, so your handler works whether you wrote it as an arrow or not — and you're free to use arrows everywhere else without a landmine waiting in your click handlers. `this` earns its keep inside classes (Part 1's OOP chapter); in a loose event handler it's just a footgun with a nicer-looking name than `currentTarget`.

---

## The mental model to keep

> **`addEventListener` is you leaving your phone number. You don't stand at the door waiting; you hand the browser a callback and walk away, and the browser calls you back — with a full report (the event object) — every time the thing happens.** The handler is a Part-1 callback, passed by name (no parentheses) so it runs *later*, not now; passed anonymously, it's a number you can never be called *off* of again. And when the browser calls, read what happened from the event object — `event.target` for what was hit, `event.currentTarget` for what you're listening on — never from `this`.

---

## Exercises — show me

All in a served page (a scratch `js-lab.html` in `~/web/`, or a section of the real site). Open DevTools; the console is half the exercise.

1. **(Q1, Q4)** A `<button>` and a `<p>`. Wire a **named** handler with `addEventListener` so each click writes `Clicked N times` into the paragraph. Show me the button doing nothing until clicked — then explain why you passed `handleClick`, not `handleClick()`, and what would have happened with the parentheses.
2. **(Q2, Q3)** A text `<input>` and a `<p>`. On `input`, mirror the field's value into the paragraph live. Then change one word to `'change'` and show me the difference in feel — narrate *when* each fires and which you'd pick for a live character counter.
3. **(Q2)** A `keydown` listener on the whole `document` that logs `event.key` and `event.code`. Press a letter, Shift+that letter, Enter, and Escape; show me how `key` and `code` differ, and predict the exact comparison you'll write later to detect Escape.
4. **(Q5)** Add a listener with a **named** function and remove it with `removeEventListener` — prove clicks stop working. Then try to remove an **anonymous** arrow handler the same way and show me it *keeps* firing. Say, in one sentence, why identity is the reason. Finish by rewriting one as `{ once: true }`.
5. **(Q6)** One `<button>`, two handlers: a regular `function` and an arrow, both logging `this === event.currentTarget`. Show me `true` then `false`, and state the rule you'll actually follow in real handlers and why it makes arrows safe to use.
