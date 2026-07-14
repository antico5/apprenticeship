# Selecting elements — pointing at exactly the node you mean

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 1: The DOM · reading time ~20–35 min · build every example in a real page.*

You have `document` — the handle to the root of the tree. In theory you could reach any node from there by walking down: `document.body.children[2].children[0]` and so on. In practice that's insane. It's brittle (add one element and every index shifts), it's unreadable (nobody can see *which* node that is), and it's slow to write. You need to say "the submit button" or "every card on the page" directly, by description, and have the browser find it for you.

Here's the good news, and it's a real gift from Layer 3: you already know a precise language for describing nodes in this tree. When you wrote `.card`, `#site-nav`, `button[type="submit"]`, `nav a` in your CSS, you were pointing at nodes in exactly this DOM. That selector language transfers *wholesale* into JavaScript. If you can select it in CSS, you can find it in JS — same syntax, no new grammar to learn. This section is about turning those selectors into live nodes you can hold.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you grab **one** element by a CSS selector — and what do you get back?
2. How do you grab **all** matching elements at once, and what kind of collection is that?
3. What's the older `getElementById`, and why does it still earn its place?
4. Why is a **NodeList not quite an array**, and what do you do about it?
5. How do you search *inside* one element instead of the whole page — and why does that matter?
6. What happens when nothing matches, and how do you keep that from crashing your code?

---

## `querySelector` — one node, by CSS selector

> **You know how to describe a node in CSS. How do you turn that description into a node you can hold in JavaScript?**

`document.querySelector(selector)`. You hand it a string — *any* CSS selector, the exact same ones you wrote in your stylesheets — and it returns the **first** element in the tree that matches, or `null` if nothing matches.

```js
document.querySelector('h1');               // the first <h1>
document.querySelector('.card');            // the first element with class="card"
document.querySelector('#site-nav');        // the element with id="site-nav"
document.querySelector('nav a');            // the first <a> inside a <nav>
document.querySelector('button[type="submit"]');  // the first submit button
```

Read those again and notice: there is *nothing new to learn here*. Every string is a selector you could paste straight into a `.css` file. The combinators (`nav a`), the attribute selectors (`[type="submit"]`), the class and id syntax — all identical. `querySelector` is CSS selectors, pointed at the live tree, returning a JavaScript object instead of applying styles.

What you get back is an **element object** — the same kind of node you met in section 1, with all its properties and methods. Store it in a variable and it's yours to read and change:

```js
const heading = document.querySelector('h1');
heading.textContent;   // read what it says
```

"First match" is worth emphasizing. If ten elements match, `querySelector` gives you exactly one — the first in document order (top to bottom). When you want a *specific* one, make your selector specific enough to match only it (that's what ids and precise classes are for). When you want *all* of them, you need the next method.

---

## `querySelectorAll` — every match at once

> **You don't want the first card — you want all of them, to do the same thing to each. Now what?**

`document.querySelectorAll(selector)`. Same selector language, but it returns **all** matching elements, as a collection called a **NodeList**:

```js
const cards = document.querySelectorAll('.card');
cards.length;   // how many matched
cards[0];       // the first one, by index
```

A NodeList is *ordered* (document order) and *indexable* (`cards[0]`), and — crucially — you can loop over it. The clean way is `forEach`, which a NodeList supports directly:

```js
cards.forEach((card) => {
  console.log(card.textContent);
});
```

Unlike `querySelector`, `querySelectorAll` never returns `null`. If nothing matches, you get an **empty** NodeList — `length` is `0`, and the `forEach` simply runs zero times. That's a mercy: you can loop over the result without checking first, and empty just means "nothing to do."

---

## `getElementById` — the old reliable

> **Before `querySelector` existed, how did people grab an element — and why is that method still everywhere?**

`document.getElementById('site-nav')`. It finds the one element whose `id` matches — note: **no `#`**, just the bare id string — and returns it, or `null` if there's no such id.

```js
document.getElementById('site-nav');    // note: 'site-nav', not '#site-nav'
document.querySelector('#site-nav');    // exactly the same result, with the #
```

Both find the same node. So why does `getElementById` survive? Two reasons. First, you'll read it constantly in existing code and tutorials, so you must recognize it. Second, it's marginally faster and reads with intent — ids are unique by the rules of HTML, so `getElementById` says "there is exactly one of these" out loud. In your *own* new code, most teams just use `querySelector` for everything so there's one tool to reach for — but know both, because the `#`-or-not-`#` difference is a real gotcha: `getElementById('#nav')` (with the `#`) finds nothing, because no element has the literal id `#nav`.

---

## A NodeList is not (quite) an array

> **A NodeList has `length` and `[0]` and `forEach`. So it's an array — right?**

No, and this catches people. A NodeList is **array-*like***: it has a `length`, it has numeric indexing, it has `forEach`. But it is *not* a real `Array`, and it's missing most of the array toolkit you leaned on in Part 1 — no `map`, no `filter`, no `reduce`, no `find`:

```js
const cards = document.querySelectorAll('.card');
cards.forEach((c) => ...);              // ✅ works
cards.map((c) => c.textContent);        // ❌ TypeError: cards.map is not a function
```

That error — `.map is not a function` — is one you *will* hit, and now you'll know exactly why: you tried to use an array method on a thing that isn't an array. The fix is one move — turn it into a real array first, then the whole toolkit is back:

```js
const titles = Array.from(cards).map((c) => c.textContent);
// or, with spread:
const titles2 = [...cards].map((c) => c.textContent);
```

`Array.from(nodeList)` (or spreading it into `[...nodeList]`) gives you a genuine array, and now `map`, `filter`, `reduce` all work. The rule of thumb: **if all you need is a loop, `forEach` on the NodeList is fine; the moment you want to `map`/`filter`/`reduce`, convert to an array first.**

(One more subtlety you'll appreciate later, mentioned now so it doesn't surprise you: the NodeList from `querySelectorAll` is a *static* snapshot — it's the matches *at the moment you called it*. If you add a new `.card` to the page afterward, that old NodeList won't grow to include it. Re-run the query to see the new one.)

---

## Scoping — searching inside one element

> **You want "the price inside *this* card," not the first price on the whole page. How do you limit the search?**

Here's the property that makes selection composable: `querySelector` and `querySelectorAll` aren't only on `document`. **Every element has them too.** Call them on an element, and the search is confined to that element's subtree:

```js
const card = document.querySelector('.card');       // search the whole page
const price = card.querySelector('.price');          // search only inside that card
```

`document.querySelector('.price')` finds the first `.price` *anywhere*. `card.querySelector('.price')` finds the first `.price` *inside `card`* — a completely different, and usually more useful, thing. This is how you handle repetition: grab all the cards, then for each card, dig for the pieces *within* it.

```js
document.querySelectorAll('.card').forEach((card) => {
  const title = card.querySelector('.title');
  const price = card.querySelector('.price');
  console.log(title.textContent, price.textContent);
});
```

Without scoping, that inner query would grab the wrong element every time — the *page's* first title, not *this card's* title. Scoping a query to a subtree is one of the most-used moves in real DOM code; the mental cue is "search **down from** this node, not from the top."

---

## When nothing matches — `null`, and the crash it causes

> **You query for something that isn't there — a typo, or an element that hasn't been added yet. What comes back, and what breaks?**

`querySelector` (and `getElementById`) return **`null`** when nothing matches. `null` is a real value — Part 1 — meaning "deliberately nothing." The trouble starts one line later, when you try to use it as if it were an element:

```js
const btn = document.querySelector('.snbmit-button');  // typo — matches nothing → null
btn.textContent = 'Go';   // 💥 TypeError: Cannot read properties of null (reading 'textContent')
```

**Read that error carefully, because it's the single most common DOM error there is.** `Cannot read properties of null` almost always means *the same thing*: your selector matched nothing, you got `null`, and then you tried to read or set a property on it. Ninety percent of the time the fix isn't in the line that crashed — it's in the selector on the line above. Check your selector: a typo, a `.` you forgot, a `#` you added to `getElementById`, or an element that genuinely isn't on the page.

When a match *might* legitimately be absent, guard it before you use it:

```js
const btn = document.querySelector('.submit-button');
if (btn) {
  btn.textContent = 'Go';
}
```

`querySelectorAll` doesn't have this problem — remember, it returns an empty NodeList, never `null`, so looping is always safe. It's the *single*-element getters (`querySelector`, `getElementById`) that hand you `null`, and it's on you to expect it.

---

## The mental model to keep

> **Selecting is turning a description into a live node. `querySelector(css)` gives you the first match (or `null`); `querySelectorAll(css)` gives you every match as a NodeList; `getElementById(id)` is the fast, `#`-less classic for the one-and-only. The selector string is the CSS you already know — no new grammar. Call these methods on an *element* instead of `document` to scope the search to that subtree. A NodeList looks like an array but isn't — `forEach` works, `map`/`filter` don't until you `Array.from` it. And the single-element getters return `null` when they miss, which is where `Cannot read properties of null` comes from — so check your selector first, and guard when absence is expected.**

---

## Exercises — show me

Serve a page with `python3 -m http.server`. Build an `index.html` with: an `<h1>`, a `<nav>` with a couple of links, and **three** `.card` blocks, each containing a `.title` and a `.price`. Give the `<nav>` an `id`. Then work in the console.

1. **(Q1, Q3)** Grab the `<h1>` three different ways: `querySelector('h1')`, and grab the nav by both `getElementById('...')` and `querySelector('#...')`. Show me they return the same node, and show me what `getElementById('#your-id')` (with the `#`) returns instead — and say why.

2. **(Q2)** Use `querySelectorAll('.card')` to get all three cards. Show me `.length`, then `forEach` over them logging each card's `.textContent`.

3. **(Q4)** On that NodeList, try `.map(c => c.textContent)` and show me the exact error. Then fix it with `Array.from(...)` (or `[...]`) and produce an array of the three titles. Explain, in a sentence, what the error was really telling you.

4. **(Q5)** Grab one card into a variable. Use *its* `querySelector('.price')` to get the price inside **that** card. Then show me how `document.querySelector('.price')` gives a different node (the page's first price) when your chosen card isn't the first. Explain the difference between the two queries.

5. **(Q6)** Deliberately query for a class that doesn't exist and store it. Show me it's `null`. Then trigger `Cannot read properties of null` by setting `.textContent` on it. Finally, rewrite it with an `if (el) { ... }` guard so it no longer crashes — and tell me where the *real* bug usually is when you see that error.
