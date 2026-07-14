# Reading and changing — making a node say and show something new

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 1: The DOM · reading time ~20–35 min · build every example in a real page.*

You can find a node now. Holding it does nothing on its own — the payoff is *changing* it, and watching the page change to match. This is where the DOM stops being a diagram and starts being interactive: you take the node you selected and rewrite what it says, swap an attribute, or flip its appearance — and because the tree is live (section 1), the browser re-renders instantly.

There are three kinds of change you'll make constantly, and this section is one each: changing an element's **content** (its text or markup), changing its **attributes** (`href`, `src`, `data-*`, and friends), and changing its **look** (which comes with a strong opinion about *how*). One of the three — injecting HTML — carries a genuine security landmine, and you're going to learn to defuse it now, at the start, rather than discover it in production.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you read and replace the **text** inside an element, safely?
2. What does `innerHTML` do that `textContent` doesn't — and why is it dangerous?
3. What exactly is **XSS**, and what's the one rule that keeps you out of it?
4. How do you read and set **attributes** — and what's the difference between an attribute and a property?
5. What are `data-*` attributes for, and how do you read them?
6. How do you change how an element *looks* — and why is `classList` the right way, not `style`?

---

## `textContent` — the safe way to read and write text

> **You've got a node. How do you find out what it says, and how do you make it say something else?**

`textContent`. Read it to get the plain text inside an element; assign to it to replace that text entirely:

```js
const heading = document.querySelector('h1');
heading.textContent;              // read: "My page"
heading.textContent = 'Welcome';  // write: the heading now reads "Welcome"
```

Assigning to `textContent` wipes whatever was inside and puts your string there instead — as **plain text**. That last part is the important guarantee: whatever string you assign is treated as literal characters, never as HTML. If you set `textContent = '<b>hi</b>'`, the page shows the literal characters `<b>hi</b>`, angle brackets and all — it does *not* create a bold element. `textContent` can't build tags. For displaying text — a username, a price, a message, a count — this is exactly what you want, and (you'll see in a moment) it's also the *safe* choice.

---

## `innerHTML` — power, and a loaded gun

> **What if you actually want a `<b>` in there — real markup, not literal brackets?**

`innerHTML`. Where `textContent` treats your string as text, `innerHTML` treats it as **HTML** — it parses the string and builds real nodes from it:

```js
const box = document.querySelector('.box');
box.innerHTML = 'Hello <b>world</b>';   // creates a real <b> element inside .box
```

Now `world` is genuinely bold, because `innerHTML` ran your string through the parser and grew new nodes in the tree. Reading `innerHTML` gives you back the markup inside an element as a string. It's powerful — one line replaces a whole chunk of a page with new structure.

And that power is exactly the danger. `innerHTML` will build *anything* your string contains — including `<script>` tags, and including HTML with event handlers baked in that run code the instant they're inserted. Which is fine when *you* wrote the string. It is a catastrophe when any part of that string came from a **user**.

---

## XSS — the one rule you don't get to forget

> **Why is "just put the data in `innerHTML`" one of the most dangerous habits in web development?**

Because of **XSS** — *cross-site scripting*. The attack is simple and it's everywhere: an attacker gets their input rendered as HTML on your page, so the browser runs *their* code as if it were *yours* — reading your users' logged-in session, stealing data, acting as them. It's one of the oldest and most common web vulnerabilities, and it comes from exactly one careless move: **taking text that came from a user and dropping it into `innerHTML`.**

Picture a comment box. A user types their comment; you show it on the page. Innocent code:

```js
// 🚨 NEVER do this with user-supplied text
commentBox.innerHTML = userComment;
```

Now a malicious user types this as their "comment":

```html
<img src=x onerror="alert('your session is mine')">
```

`innerHTML` dutifully parses it, creates an `<img>` with a broken source, the browser fails to load `x`, fires the `onerror` handler — and *their* JavaScript runs on your page, in your users' browsers. Swap the harmless `alert` for code that ships the user's cookies to the attacker's server, and you've handed over accounts. The user never had to break in; you invited their code in and ran it.

Here's the whole defense, and it's a single sentence:

> **Never put untrusted text into `innerHTML`. For anything a user typed — or anything you got from a server as data — use `textContent`.**

Watch why `textContent` is the fix, not just a preference. Feed that same attack string to `textContent`:

```js
commentBox.textContent = userComment;  // ✅ safe
```

The page now *displays the literal text* `<img src=x onerror=...>` — visible, inert, doing nothing, because `textContent` never builds tags. The attack becomes harmless characters on screen. This is the reflex to build **now**: text goes in with `textContent`; `innerHTML` is reserved for markup **you** control, and never for user input. (Layer 5 will introduce libraries that sanitize HTML when you truly must render user markup — but the default, forever, is `textContent`.)

---

## Attributes vs properties — `getAttribute`, `setAttribute`, and a subtlety

> **Text is one thing. How do you change an element's `href`, `src`, or `disabled` — its attributes?**

Two ways, and the difference between them is a classic source of confusion, so let's be precise.

The **attribute** is what's written in the HTML: `<a href="/about">`. You read and write attributes with `getAttribute` / `setAttribute`:

```js
const link = document.querySelector('a');
link.getAttribute('href');           // "/about"
link.setAttribute('href', '/contact');  // change it
```

But element objects *also* expose many attributes as direct **properties** — `link.href`, `img.src`, `input.value`, `button.disabled`. These are usually more convenient:

```js
link.href;                 // often the full resolved URL, e.g. "http://localhost:8000/about"
input.value = 'hello';     // set the current text in a text field
button.disabled = true;    // a real boolean property
```

Most of the time property and attribute agree and you can use whichever reads better. The subtlety — and the one that will bite you — is `input.value`. The **attribute** (`getAttribute('value')`) reflects the *original* value written in the HTML; the **property** (`input.value`) reflects what the user has *currently typed*. When you want to read what's in a form field right now, you want the **property** (`input.value`), essentially always. Rule of thumb: reach for the **property** for live state (`value`, `checked`, `disabled`); reach for `getAttribute`/`setAttribute` when you specifically want what's written in the markup, or for attributes with no property of their own.

---

## `data-*` — attaching your own data to an element

> **You want to stash a piece of your own information on an element — this button's product id, this row's record number. Where does it go?**

Not in a random attribute you invent (`productid="42"` is invalid HTML and unreliable). HTML gives you a sanctioned place: any attribute prefixed **`data-`** is yours to use, valid and ignored by the browser's own machinery:

```html
<button data-product-id="42" data-in-stock="true">Add to cart</button>
```

You read them through the `dataset` property, which turns each `data-foo-bar` into a camelCase key `fooBar`:

```js
const btn = document.querySelector('button');
btn.dataset.productId;   // "42"   (from data-product-id)
btn.dataset.inStock;     // "true" (from data-in-stock)
btn.dataset.productId = '43';  // writes it back to the attribute
```

This is how you connect a DOM element to *your* data — "which product does this button belong to?" — without abusing ids or classes. You'll use it constantly once events arrive next chapter: a click lands on a button, and `dataset.productId` tells your code *which* product. Note everything in `dataset` is a **string** (`"42"`, not `42`); convert with `Number(...)` when you need a number.

---

## `classList` — flip a whole look by name

> **You want the element to *look* different — highlighted, hidden, active. How, and where should that styling actually live?**

The clean answer reaches all the way back to a decision you made in Layer 3. You styled by **class** — you put `class="card"`, `class="active"`, `class="error"` on elements and defined what each one *looks like* in your CSS. The look lives in the stylesheet, named by meaning. JavaScript's job, then, isn't to describe the look — it's to decide *which named looks apply right now*. And that's exactly what **`classList`** does:

```js
const box = document.querySelector('.box');
box.classList.add('active');       // add the class → its CSS rules now apply
box.classList.remove('active');    // take it away
box.classList.toggle('active');    // add if absent, remove if present — one call
box.classList.contains('active');  // true/false — is it on?
```

`toggle` is the star. "Is this menu open? Flip it." "Is this row selected? Flip it." One call, and whatever CSS you attached to `.active` (or `.open`, or `.hidden`) appears or vanishes. Your CSS did all the visual work; your JavaScript just flipped a switch. This keeps the two languages doing their own jobs — CSS describes appearance, JS decides state — the same separation of concerns Layer 3 sold you, now enforced from the JS side.

---

## `style` vs `classList` — why classes win

> **There's also `element.style.color = 'red'`. It works. So why is `classList` "the right way" and this the wrong one?**

`element.style` sets **inline styles** directly on the element — the equivalent of writing a `style="..."` attribute by hand:

```js
box.style.color = 'red';
box.style.display = 'none';
```

It works, and there are narrow cases for it (a value you *compute* at runtime — a position from a drag, a width from a measurement). But as your default for "make it look different," it's a mistake, for the same reasons inline styles were a mistake in Layer 3:

- **It scatters styling across your JavaScript.** Now the look of a thing is defined in two places — your CSS *and* random lines of JS — and future-you has to grep both to understand why something is red.
- **It's verbose and multiplies.** A "highlighted" state might mean five style changes. That's five lines of `.style.x =` to add and five more to undo — versus `classList.toggle('highlighted')`, one line, with all five declarations sitting together in one CSS rule.
- **It fights the cascade.** Inline styles are hard to override and hard to reason about.

So the rule: **describe looks in CSS as named classes; use `classList` to turn them on and off. Reach for `style` only for genuinely dynamic, computed values that can't be a class.** You already put the effort into meaningful class names in Layer 3 — `classList` is where that investment pays off.

---

## The mental model to keep

> **Changing a node is changing an object's properties, and the live tree re-renders to match. For text, use `textContent` — it's plain and it's safe. For markup, `innerHTML` builds real nodes, but it will build an attacker's nodes too, so it's *only* for HTML you control — never user input (that's XSS; `textContent` is the defense). Attributes: `getAttribute`/`setAttribute` for what's in the markup, direct properties (`value`, `checked`, `disabled`) for live state, and `data-*` via `dataset` to hang your own data on an element. For looks: keep the appearance in CSS as named classes and flip them with `classList.add/remove/toggle` — let JS decide *state*, let CSS decide *appearance* — and save `element.style` for computed values that can't be a class.**

---

## Exercises — show me

Serve a page (`python3 -m http.server`). Build an `index.html` with an `<h1>`, a `<p class="box">`, an `<a>` link, a text `<input>`, and a `<button data-product-id="42">`. In your CSS, define `.active { background: yellow; }` and `.hidden { display: none; }`. Work in the console.

1. **(Q1)** Read the `<h1>`'s `textContent`, then reassign it. Now set it to the literal string `'<b>bold?</b>'` and show me the page displays the angle brackets as text, *not* a bold word. Say why.

2. **(Q2, Q3)** On `.box`, set `innerHTML = 'Hello <b>world</b>'` and show me a *real* bold word appears. Then simulate an attack: set `.box`'s `innerHTML` to `'<img src=x onerror="alert(\'xss\')">'` and show me the `alert` fires. Finally, set `.box`'s **`textContent`** to that same string and show me it's now harmless text on screen. In two sentences: what is XSS, and what's the one rule?

3. **(Q4)** Change the link's destination with `setAttribute('href', ...)` and confirm with `getAttribute('href')`. Then type something into the `<input>` by hand, and in the console compare `input.getAttribute('value')` with `input.value`. Explain why they differ.

4. **(Q5)** Read `button.dataset.productId` (show it's `"42"`, a string). Convert it to a number with `Number(...)`. Then set a new `data-*` value via `dataset` and confirm it appears on the element in the Elements panel.

5. **(Q6)** Use `classList.toggle('active')` on `.box` a few times and show me the yellow background appearing and disappearing — with *no* styling written in your JS. Then do the same visual change with `box.style.background = 'yellow'`. In your own words: why is the `classList` version the one to prefer?
