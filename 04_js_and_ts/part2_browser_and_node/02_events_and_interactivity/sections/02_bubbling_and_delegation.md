*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 2: Events & interactivity · reading time ~25–35 min · build every example in a real page.*

# Bubbling & delegation — the event travels

Here's a puzzle that looks trivial and isn't. You have a button inside a card inside the page body. You attach a click listener to the button, another to the card, another to the body. You click the button *once*. How many of those three listeners fire?

All three. A single click is not a single event fired at a single element — it's an event that **travels a path** through the tree, and every element on that path with a matching listener gets a turn. Most days you can ignore this and nothing breaks. But understanding the journey is what turns one listener into a tool that can handle a thousand elements — including elements that don't exist yet when the page loads. That last part is not a nicety; it's the difference between code that works on a static page and code that works on a real app.

---

## Questions you'll be able to answer

Read with these in mind. By the end you should be able to answer each one in your own words — and in the exercises, prove it in a served page.

1. When you click, what path does the event travel through the tree?
2. What's the difference between `event.target` and `event.currentTarget`?
3. What is **event delegation**, and why is it the only sane way to handle a list whose items change?
4. What do `preventDefault` and `stopPropagation` each do — and why is reaching for the wrong one a real bug?

---

## The journey — capture, target, bubble

> **A click lands on a button that's nested three levels deep. Before and after it "reaches" the button, what does the event actually do?**

It makes a round trip. Every event that happens on an element travels the tree in three phases:

1. **Capture** — the event starts at the top (`document`) and travels *down* through every ancestor toward the element that was hit: `html` → `body` → `section` → `button`.
2. **Target** — it arrives at the actual element that was clicked (`event.target`).
3. **Bubble** — it travels back *up* the same ancestors to the top: `button` → `section` → `body` → `html`.

Picture a stone dropped into the deepest element: the ripple runs down to it (capture), touches it (target), then rises back up (bubble). By default, **your listeners fire during the bubble phase** — on the way up. That's why clicking the deep button also triggers the card's listener and the body's listener: the event bubbles up through both of them, and each fires in turn, innermost first.

You can opt a listener into the *capture* phase with a third argument, but you'll rarely want to — name it so it's not a mystery when you see it:

```js
parent.addEventListener('click', handler, true);          // fire during CAPTURE (top-down)
parent.addEventListener('click', handler, { capture: true }); // same thing, clearer
parent.addEventListener('click', handler);                // default: fire during BUBBLE (bottom-up)
```

Bubbling is not a quirk to work around. It is the *mechanism* that makes the powerful pattern in this leaf possible — so before treating it as a problem, learn to use it as a feature.

---

## `target` versus `currentTarget` — the two elements in every handler

> **Leaf 1 said `event.target` is "what was hit" and `event.currentTarget` is "what you attached to." On a simple button they're the same element. When are they different — and why does it matter?**

They diverge the moment the event **bubbles**. Put one listener on a `<ul>` and click an `<li>` inside it:

- `event.target` — the `<li>` you actually clicked (where the event *originated*). If the `<li>` contained a `<span>` and you hit the span, `target` is the `<span>` — the deepest thing under the pointer.
- `event.currentTarget` — the `<ul>`, always. It's the element *whose listener is currently running* — the one you attached to.

```js
const list = document.querySelector('#colors');

list.addEventListener('click', (event) => {
  console.log('target:', event.target);            // the <li> (or a <span> inside it) — varies per click
  console.log('currentTarget:', event.currentTarget); // the <ul> — the same every time
});
```

Click different list items and watch `target` change while `currentTarget` holds steady. Internalize this pair, because the entire next section is built on it: *one* listener on the parent (`currentTarget`), asking each event *where did you come from?* (`target`). Leaf 1 told you to prefer `currentTarget` over `this`; here's the payoff — a listener on a parent, reading `target`, is a design, not an accident.

---

## Event delegation — one listener for children that don't exist yet

> **You're building a todo list. Items get added, checked, and deleted while the page is running. If every item needs a click handler, when do you attach it — and what about items the user hasn't created yet?**

This is the question that breaks the naïve approach, so let's watch it break. The obvious move is a listener per item:

```js
// The naïve way — a listener on every item
document.querySelectorAll('#todos li').forEach((li) => {
  li.addEventListener('click', () => li.classList.toggle('done'));
});
```

It works — for exactly the items that exist *the moment this code runs*. Add a new todo a second later and it's dead: it has no listener, because the loop already finished before it was born. So you'd have to remember to attach a handler to every single new element, in every place that creates one, forever — and detach them when items are removed, or leak memory. That bookkeeping is precisely the kind of "you must remember, everywhere" tax this chapter is teaching you to distrust.

**Event delegation** dissolves the whole problem by using bubbling. Instead of N listeners on N children, put **one** listener on a parent that outlives them all, and when a click bubbles up, ask `event.target` which child it came from:

```js
const list = document.querySelector('#todos');

list.addEventListener('click', (event) => {
  const item = event.target.closest('li');   // walk up from what was hit to the nearest <li>
  if (!item) return;                          // clicked the list's padding, not an item — ignore
  item.classList.toggle('done');
});
```

One listener, on the `<ul>`. Now watch it cover the future for free:

```js
function addTodo(text) {
  const li = document.createElement('li');   // chapter 1
  li.textContent = text;
  list.append(li);                            // no listener attached — and none needed
}

addTodo('Serve the page');   // click it — it toggles. The <ul>'s listener caught the bubble.
```

The new `<li>` never got its own handler, yet clicking it works, because the click **bubbles up to the `<ul>`**, whose one listener was already there and always will be. That's delegation: *delegate* the handling of many children to a single durable ancestor. The `event.target.closest('li')` line is the workhorse — `closest(selector)` walks up from the exact element hit (maybe a `<span>` inside the `<li>`) to the nearest matching ancestor, so your handler works no matter how deep the real click landed. Add a guard (`if (!item) return`) for clicks that miss any item, and you have a handler that manages an entire dynamic list with one registration. You'll use this exact shape for the todo list in leaf 5.

---

## `preventDefault` and `stopPropagation` — two different jobs

> **Sometimes you want to stop the browser's built-in reaction — a link navigating, a form reloading the page. Sometimes you want to stop the event from reaching other listeners. These sound similar. They are not. Which is which?**

They are completely different tools, and reaching for the wrong one is a genuine, hard-to-spot bug — so pin down what each actually stops:

- **`event.preventDefault()`** cancels the **browser's default action** for this event. A click on a link *wants* to navigate; a submit *wants* to reload the page with the form data; Space on a checkbox *wants* to toggle it. `preventDefault()` says *"I'm handling this myself — don't do your built-in thing."* It does **not** stop the event from travelling.
- **`event.stopPropagation()`** stops the event's **journey through the tree** — it won't continue bubbling up to ancestor listeners (or, in capture, down to descendants). It does **not** stop the browser's default action.

They're on different axes entirely — one is about the *browser's behaviour*, the other about *other listeners*:

| You want to… | Reach for | You do **not** get |
|---|---|---|
| Stop a link navigating / a form reloading | `preventDefault()` | it still bubbles to parents |
| Handle a submit in JS instead of the browser | `preventDefault()` | (leaf 3's opening line) |
| Stop a click reaching a parent's listener | `stopPropagation()` | the default action still happens |
| Both | call **both** | — |

`preventDefault()` you will use constantly and safely — it's how leaf 3 takes over form submission, and how you stop a "#" link from jumping the page. `stopPropagation()` deserves a warning label. It's tempting as a quick fix — *"a click on my dropdown is closing itself because it bubbles up to the document's close-everything listener, so I'll just stop it propagating."* But that silently severs the event for **every** other listener up the tree, including ones you didn't write and delegation you set up on purpose. It's a scalpel that people use as a hammer, and the wounds are invisible until some unrelated feature mysteriously stops receiving clicks. There *are* legitimate uses — the modal in leaf 4 uses one so a click *inside* the dialog doesn't count as a click on the backdrop — but the honest default is: **you almost always want `preventDefault`, and almost never want `stopPropagation`.** When you feel the urge to stop propagation, first ask whether a `target` check would do the job without lying to the rest of the page.

---

## The mental model to keep

> **A click isn't a pinprick on one element — it's a ripple that runs down the tree to what you hit and back up through every ancestor. Stop fighting that and start using it: one smart listener on a durable parent beats a hundred fragile ones on children, because the event *comes to you* and carries its origin (`event.target`) with it.** `currentTarget` is where you're standing; `target` is where the event was born; `closest()` bridges them. And keep the two "stop" verbs straight — `preventDefault` cancels the *browser's* reaction (your friend, used constantly), `stopPropagation` cancels *other listeners'* reactions (a scalpel, used rarely and never as a reflex).

---

## Exercises — show me

All in a served page. Keep the console open.

1. **(Q1)** Nest a `<button>` in a `<div>` in the `<body>`. Attach a click listener to all three that each `console.log` their own name. Click the button once and show me **three** logs, innermost first — then explain the path the event took to produce that order.
2. **(Q2)** One listener on a `<ul>` that logs both `event.target` and `event.currentTarget`. Click several different `<li>`s (put a `<span>` inside one and click *that*). Show me `target` changing while `currentTarget` stays the `<ul>`, and say which one you'd use to identify the clicked row.
3. **(Q3)** Build a delegated list: one listener on the `<ul>` toggles a `done` class on the clicked `<li>` via `event.target.closest('li')`. Then add a button that appends **new** `<li>`s at runtime. Prove the new items respond to clicks with **no** new listener — and articulate why the naïve per-item approach would have missed them.
4. **(Q4)** A real `<a href="https://example.com">` link. Add a click handler that calls `preventDefault()` and logs "handled" instead. Show me the page *not* navigating. Then remove `preventDefault` and show it navigating again — one sentence on what default action you were cancelling.
5. **(Q4)** With the nested button/div/body from #1: add `stopPropagation()` in the button's handler and show me the parent logs *disappear*. Then state, in your own words, why this is a tool to use sparingly and what quieter alternative (a `target` check) often replaces it.
