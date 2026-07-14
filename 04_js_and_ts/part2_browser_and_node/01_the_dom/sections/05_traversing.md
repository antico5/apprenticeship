# Traversing the tree — moving from a node you already hold

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 1: The DOM · reading time ~20–35 min · build every example in a real page.*

Selecting (section 2) answers "find me the node that matches this description." But sometimes you don't have a description — you have a *node*, and you want the one *next to it*: the paragraph right after this heading, the card that *contains* this button, the parent to hide, the next row down. The thing you want is defined by its **position relative to a node you already hold**, and no CSS selector cleanly says "the sibling of *this specific element I'm pointing at*."

For that you **traverse** — walk the tree from a node to its neighbors. It's the same tree from section 1, with the same family words you learned in Layer 3: *parent*, *child*, *sibling*. This section gives you the properties that step in each direction, and — just as important — the judgment for when traversal is the right tool and when you should just run another query. This matters more than it looks: next chapter, every click hands you *the exact element clicked*, and traversal from that element is how you find everything around it. You're learning the move you'll lean on hardest once events arrive.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. From a node, how do you step **up** to its parent and **down** to its children?
2. How do you step **sideways** to the next and previous sibling?
3. Why do the property names keep saying "**Element**" — what's the difference from the plain versions, and which should you use?
4. What does `closest` do, and why is it the traversal workhorse?
5. When is traversal the right tool, and when should you just run another `querySelector` instead?

---

## Up and down — parent and children

> **You're holding a node. How do you get to the one above it, and the ones inside it?**

Step **up** to the parent with `parentElement`:

```js
const price = document.querySelector('.price');
price.parentElement;   // the element that contains .price — e.g. its .card
```

Step **down** to the children with `children` — a collection of the element's direct element-children (one level down, not grandchildren):

```js
const list = document.querySelector('ul');
list.children;            // an HTMLCollection of the <li>s
list.children[0];         // the first <li>
list.firstElementChild;   // also the first <li>
list.lastElementChild;    // the last <li>
```

`children` is like the NodeList from section 2 in feel — ordered, indexable, has `length` — and it's array-*like*, not an array, so the same rule applies: `Array.from(list.children)` when you want `map`/`filter`. `firstElementChild` and `lastElementChild` are the convenient shortcuts for the ends.

Why `parentElement` and not the shorter `parentNode`? The same Element-vs-node theme, once more. `parentNode` returns the parent whatever kind of node it is; `parentElement` returns it only if it's an element, and `null` otherwise. In practice they agree everywhere except right at the very top of the tree: the `<html>` element's `parentNode` is the `document` object (not an element), while its `parentElement` is `null`. That difference rarely matters day to day, but `parentElement` is the honest one — it promises you an element or nothing — so it's the default to reach for, keeping you in the tidy world of elements.

---

## Sideways — the siblings

> **You have one `<li>`. How do you get to the next one down, or the one above it?**

`nextElementSibling` and `previousElementSibling` — the elements immediately after and before, sharing the same parent:

```js
const item = document.querySelector('li');
item.nextElementSibling;      // the <li> right after it (or null at the end)
item.previousElementSibling;  // the <li> right before it (or null at the start)
```

These return `null` when there's no sibling in that direction — the last item has no `nextElementSibling` — so the same "guard for `null`" caution from section 2 applies before you use the result. Chaining them walks along a row of siblings: `item.nextElementSibling.nextElementSibling` is two down.

---

## Why every name says "Element"

> **`parentElement`, `nextElementSibling`, `firstElementChild` — why the mouthful? Isn't there a shorter `parentNode`, `nextSibling`, `firstChild`?**

There is, and this is section 1's whitespace surprise coming back to bite. Remember: the tree is full of **text nodes** for the whitespace between your tags. The *plain* traversal properties — `nextSibling`, `firstChild`, `childNodes` — count **all nodes**, whitespace text nodes included. So on nicely-indented HTML, `firstChild` of your `<ul>` is very often not the first `<li>` at all — it's the invisible text node made from the newline and spaces before it:

```js
list.firstChild;         // 😖 probably a whitespace #text node
list.firstElementChild;  // 🙂 the first <li>, reliably

item.nextSibling;         // 😖 often a whitespace #text node
item.nextElementSibling;  // 🙂 the next actual element
```

The rule writes itself: **use the `...Element...` versions.** `parentElement`, `children`, `firstElementChild`, `lastElementChild`, `nextElementSibling`, `previousElementSibling` — this family skips the whitespace and gives you the tags you actually pictured. The plain versions have their uses (working with text nodes deliberately), but as your default for walking between *elements*, the Element-flavored properties save you from a whole category of "why is my next sibling blank?" confusion.

---

## `closest` — jump up to the nearest matching ancestor

> **You clicked a tiny delete button. You need the whole card it lives in — which might be its parent, or its grandparent, or five levels up. How do you get there without counting `.parentElement.parentElement.parentElement`?**

`closest(selector)`. Call it on a node and it walks **up** the tree — checking the node itself first, then its parent, then *its* parent, and so on — and returns the **first ancestor that matches the CSS selector**, or `null` if it reaches the top without a match:

```js
const btn = document.querySelector('.delete-btn');
btn.closest('.card');   // the nearest enclosing .card, however many levels up
```

This is the traversal workhorse, and it's why: it's *robust to nesting*. You don't have to know or care whether the button is wrapped in one `<div>` or three — `closest('.card')` climbs until it finds the card and stops. Note the useful detail that it checks the starting node *itself* first: `card.closest('.card')` returns the card you started on. That "self counts" rule is exactly what you want when you're handed an element that might already *be* the container you're after, or might be something nested inside it — one call handles both cases without you branching on which it is. Compare that with `btn.parentElement.parentElement`, which breaks the instant someone adds or removes a wrapper. `closest` says what you *mean* — "the card this thing is inside" — instead of a brittle count of steps.

It's the natural partner to next chapter's events. A click gives you the exact little element clicked; `closest('.card')` turns that into "the card it belongs to," and `dataset.id` on that card (section 3) tells you *which* record. That three-step move — clicked element → `closest` to the container → read its data — is one of the most common patterns in all of frontend code. You're meeting its middle piece here.

---

## When to traverse, and when to just query again

> **You can often reach the same node two ways — walk to it, or run a fresh `querySelector`. Which is right?**

A judgment worth getting right, because the wrong choice makes code either brittle or confusing:

- **Traverse when the thing you want is defined *relative to* a node you already hold** — "*this* button's card," "the row *after* this one," "the parent of the element I was just handed." The relationship is structural and local. A fresh page-wide query can't express "*this* one's sibling"; traversal can. This is overwhelmingly the case when you're handed an element (by an event, or by a loop over `querySelectorAll` results) and need its surroundings.

- **Query when the thing you want is defined *by identity or description*** — "the site nav," "every `.card` on the page," "the element with id `total`." That's a job for `getElementById` / `querySelector` / `querySelectorAll`. Don't traverse across half the tree with `parentElement.parentElement.children[3]` to reach something you could name with a selector — that's brittle and unreadable.

- **`closest` is the bridge between them** — it's traversal (it starts from a node you hold and moves *up*) that takes a selector (like a query). Reach for it whenever you have an inner element and want a described *ancestor* of it. It's the one to remember.

And a combined move you'll use constantly: **scope a query to a traversed node.** "The price inside *this* card" is `btn.closest('.card').querySelector('.price')` — climb up to the card with traversal, then search *down* inside it with a scoped query (section 2). Traversal gets you to the right neighborhood; a scoped query finds the right house on that street.

---

## The mental model to keep

> **From any node you can walk the tree: `parentElement` up, `children` / `firstElementChild` / `lastElementChild` down, `nextElementSibling` / `previousElementSibling` sideways. Prefer the Element-flavored properties — the plain ones (`firstChild`, `nextSibling`) count whitespace text nodes and will hand you blanks. `closest(selector)` is the workhorse: it climbs to the nearest matching ancestor, robustly, however deep the nesting. Reach for traversal when what you want is defined *relative to* a node you already hold; reach for a query when it's defined by identity or description; and combine them — traverse to the right container, then scope a query inside it.**

---

## Exercises — show me

Serve a page (`python3 -m http.server`). Build an `index.html` with two or three `.card` blocks; inside each card put a `.title`, a `.price`, and a `<button class="delete-btn">×</button>`. Indent the HTML normally (the whitespace matters for exercise 2). Work in the console.

1. **(Q1, Q2)** Grab one `.price`. From it, step to `parentElement` (its card), then from the card to `firstElementChild` and `lastElementChild`. Grab one card's `.title` and step to its `nextElementSibling`. Show me each hop landing on the node you expected.

2. **(Q3)** On a card, compare `firstChild` with `firstElementChild`, and `.children.length` with `.childNodes.length`. Show me the difference and explain — in one sentence — where the extra stuff in the plain versions comes from.

3. **(Q4)** Grab a `.delete-btn` and use `closest('.card')` to get its enclosing card. Then show me that `btn.parentElement.parentElement` reaches the same card *today* — and explain why `closest` is the one you'd actually write, and what would break the `parentElement.parentElement` version.

4. **(Q4, Q5)** Combined move: from a `.delete-btn`, get "the price in this same card" — `closest('.card')` up, then a scoped `.querySelector('.price')` down. Show me the right price. Then get it a *second* way with a page-wide `document.querySelector('.price')` and show me that gives a *different* price when the button isn't in the first card. Which approach is correct here, and why?

5. **(Q5)** In your own words: give me one case where traversal is clearly right and one where a fresh query is clearly right — and say what `closest` has in common with each.
