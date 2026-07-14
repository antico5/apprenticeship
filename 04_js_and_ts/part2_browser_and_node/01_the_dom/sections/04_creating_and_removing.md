# Creating and removing — building the tree from data

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 1: The DOM · reading time ~20–35 min · build every example in a real page.*

Everything so far has edited nodes that were *already in your HTML* — you wrote the `<h1>`, and JS changed its text. But look at any real app: a to-do list with items that weren't in the file, a table of search results, a feed of posts, a cart of products. None of those rows exist in the HTML the server sent. They're **conjured by JavaScript from data** — an array of items becomes an array of DOM nodes, grown into the tree at runtime.

This is the section where "the DOM is a live tree JS can change" graduates into "JavaScript *builds* the tree." And it's where a pattern appears that quietly runs the rest of your frontend career: your real information lives in a **JavaScript array**, and the DOM is a *rendering* of that array. Data first, DOM derived. Get this pattern into your hands now, by hand, because it is the exact idea React (Layer 5) will later automate — and you'll understand React because you built its manual version here.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you make a brand-new element that isn't in your HTML?
2. Once you've made a node, how do you put it *into* the page — and in the right spot?
3. How do you remove a node, and how do you copy one?
4. What's the professional pattern for turning an **array of data** into a list of DOM nodes?
5. Why hold your data in a JS array at all, instead of just reading it back out of the DOM?

---

## `createElement` — a node with no home yet

> **The element you want isn't in your HTML. How do you make one from nothing?**

`document.createElement(tagName)`. Hand it a tag name and it returns a fresh element — a real node, but a **detached** one: it exists in memory and it's yours to configure, but it is **not on the page yet** because you haven't put it anywhere:

```js
const li = document.createElement('li');   // a new <li>, floating, invisible
```

Nothing appears on screen. That's expected and important: creating and *inserting* are two separate steps. First you build and fill the node — using everything from the last section — then you graft it into the tree.

```js
const li = document.createElement('li');
li.textContent = 'Buy coffee';       // fill it (textContent — safe, from §3)
li.classList.add('todo-item');       // style it by class (classList — from §3)
li.dataset.id = '1';                 // hang your data on it (data-* — from §3)
```

Still invisible — it has no place in the tree. Time to insert it.

---

## Inserting — `append`, `prepend`, `before`, `after`

> **You've built a node. How do you put it into the page, exactly where you want it?**

You pick a node already in the tree and insert relative to it. Four verbs cover almost everything, and they split into two pairs — *inside* vs *beside*:

Put a node **inside** a parent, as a child:

```js
const list = document.querySelector('ul');
list.append(li);    // add as the LAST child
list.prepend(li);   // add as the FIRST child
```

Put a node **beside** a target, as a sibling:

```js
const target = document.querySelector('.marker');
target.before(newNode);  // insert just BEFORE target, same parent
target.after(newNode);   // insert just AFTER target, same parent
```

The instant you call one of these, the node is in the live tree and the browser paints it. `append` is the one you'll use most — "add this to the end of that list" is the overwhelmingly common case. All four accept multiple arguments and even plain strings (`list.append(li, 'some text')`), which is handy.

There's also **`insertAdjacentHTML`**, the bridge to last section's `innerHTML`: it parses an HTML *string* and drops the resulting nodes at a named position, without disturbing what's already there:

```js
list.insertAdjacentHTML('beforeend', '<li class="todo-item">Buy tea</li>');
```

The position keywords are `'beforebegin'`, `'afterbegin'`, `'beforeend'`, `'afterend'` (before/inside-front/inside-back/after). It's concise, but it carries the **exact same XSS rule** as `innerHTML`: because it parses a string as HTML, never build that string out of untrusted user input. For markup you control, it's a tidy one-liner; for user data, build nodes with `createElement` + `textContent` instead.

---

## Removing and cloning

> **How do you take a node *out* of the page, and how do you copy one?**

Removing is a single, well-named method — call it on the node you want gone:

```js
li.remove();   // detaches it from the tree; it vanishes from the page
```

That's the modern way — no reaching for the parent, no awkward `parent.removeChild(child)` (you'll *see* that older form in existing code, so recognize it, but write `.remove()`).

Cloning copies a node:

```js
const copy = li.cloneNode(true);   // true = deep copy: the node AND everything inside it
```

The boolean matters: `cloneNode(true)` copies the element *and its descendants* (a whole card with its contents); `cloneNode(false)` copies just the element shell, empty. A clone is detached, like a freshly created node — you still have to insert it somewhere. Cloning is handy when you keep a hidden `<template>` node as a blueprint and stamp out copies, but for most list-building you'll create fresh nodes, which is where we're headed.

---

## The pattern that runs everything: render a list from data

> **You have an array of items. How do you turn it into a list of DOM nodes — the right way?**

This is the heart of the section. Start with the data as a plain JavaScript array — the values you learned to model in Part 1:

```js
const todos = [
  { id: 1, text: 'Buy coffee', done: false },
  { id: 2, text: 'Write section 4', done: true },
  { id: 3, text: 'Serve the page', done: false },
];
```

Now write a **render function** whose whole job is: take that array, produce the DOM to match it. The shape is always the same three moves — find the container, clear it, loop the data and build a node per item:

```js
function render(items) {
  const list = document.querySelector('#todo-list');
  list.textContent = '';                    // 1. clear out whatever's there

  items.forEach((item) => {                 // 2. one node per data item
    const li = document.createElement('li');
    li.textContent = item.text;             //    fill from the data (safe: textContent)
    li.dataset.id = item.id;                //    remember which item this node is
    if (item.done) li.classList.add('done');//    reflect state via a class
    list.append(li);                        // 3. graft it into the tree
  });
}

render(todos);   // the page now shows three <li>s that were never in your HTML
```

Read what happened. Your HTML had an empty `<ul id="todo-list">`. Your *data* had three items. The render function walked the data and grew three `<li>` nodes into the tree. Change the data and call `render` again, and the list rebuilds to match:

```js
todos.push({ id: 4, text: 'Buy tea', done: false });
render(todos);   // now four <li>s — the DOM followed the data
```

That "clear, then rebuild from the array" rhythm is deliberately simple — it's the easiest correct thing, and it's how you'll build every list in this chapter. (It rebuilds *everything* each time, which is wasteful for big lists — hold that thought; it's precisely the inefficiency React exists to solve, and you'll feel it before you're handed the fix.)

---

## Why the array is the source of truth

> **Why keep a separate `todos` array at all? The text is right there in the `<li>`s — why not just read it back out of the DOM?**

Because the moment the DOM is your only copy of the data, you're in a world of pain — and naming that pain now is the whole point of building this by hand.

Think about "mark item 2 done." If the array is the truth, that's `todos[1].done = true; render(todos)` — change the data, re-render, done. If the *DOM* is the truth, you have to find the right `<li>`, toggle its class, and hope every place that cares about "done" reads it back correctly and consistently. Now add "count how many are done," "hide the done ones," "save to a server." With the array, each is a trivial operation on plain data (`todos.filter(t => t.done).length`). With the DOM as truth, each is a fiddly tree query, and the moment two of them disagree about the state, you have a bug you can't see.

So the discipline, and it's a career-long one:

> **Your data lives in JavaScript (an array, an object). The DOM is a *picture* of that data, produced by a render function. To change what's on screen, you change the data and re-render — you don't hand-edit the DOM as if it were the truth.**

This is *exactly* the model React formalizes — "UI is a function of state" is this sentence in a lab coat. You're building the manual version: `state` is your `todos` array, and `render` is your by-hand version of what React does automatically. When React arrives in Layer 5 and updates the page for you the instant the data changes, it won't be magic — it'll be relief from the `render()`-calling and DOM-clearing you're doing here by hand. (One piece is still missing: right now *you* call `render` from the console. Wiring it to a button click is the next chapter — events — and that's when this becomes a real, usable app.)

---

## The mental model to keep

> **JavaScript can mint new nodes (`createElement`) and graft them into the live tree (`append`/`prepend` inside, `before`/`after` beside, `insertAdjacentHTML` from a controlled string), remove them (`remove`) and copy them (`cloneNode(true)`). But the pattern that matters more than any single method is this: keep your real data in a JavaScript array, and write a render function that rebuilds the DOM from it — clear the container, loop the data, create-fill-append one node per item. The array is the source of truth; the DOM is its rendering. Change the data, re-render. That's the manual version of state-driven UI — the exact idea React will one day do for you.**

---

## Exercises — show me

Serve a page (`python3 -m http.server`). Give it an empty `<ul id="todo-list"></ul>` and a little CSS — say `.done { text-decoration: line-through; opacity: 0.6; }`. Do the building in a `<script>` at the bottom of the page (or type it in the console).

1. **(Q1, Q2)** With `createElement`, build a single `<li>`, set its `textContent`, add a class, and `append` it to the list. Show me it appear. Then `prepend` a second one and show me it lands at the *top*, not the bottom.

2. **(Q3)** Remove one of your `<li>`s with `.remove()` and show it vanish. Then `cloneNode(true)` one of them, append the copy, and show me the duplicate.

3. **(Q4)** Define a `todos` array of at least three objects (`{ id, text, done }`). Write a `render(items)` function that clears `#todo-list` and builds one `<li>` per item, adding the `done` class when `item.done` is true and stashing `item.id` in `dataset.id`. Call it and show me the list matching the data.

4. **(Q4, Q5)** Without touching the DOM by hand: `push` a new todo onto the array and call `render(todos)` again — show me the new row appear. Then flip one item's `done` to `true` in the *array*, re-render, and show me the strike-through appear. Narrate: what did you change, and what redrew?

5. **(Q5)** In your own words: why is holding the data in the `todos` array better than reading the text back out of the `<li>`s when you want to, say, count how many are done? Connect it to what React will later do for you.
