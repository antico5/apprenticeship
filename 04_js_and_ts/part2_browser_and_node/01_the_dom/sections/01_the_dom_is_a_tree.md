# The DOM is a tree — the live model JavaScript gets to change

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 1: The DOM · reading time ~20–35 min · build every example in a real page.*

Back in Layer 3 you drew a tree on paper. You took a scrap of HTML, and node by node you turned it into a diagram: `html` at the top, `body` under it, `h1` and `p` hanging off that, the text dangling at the leaves. You learned its name — the **DOM**, the Document Object Model — and you learned that the browser builds it by parsing your HTML text. And the last thing that lesson told you was a line of foreshadowing that we left deliberately unfinished: *JavaScript can change that tree while the page is open. That's what the next layer is for.*

This is the next layer. That tree you drew on paper is a real object, alive in the browser's memory right now, and JavaScript holds a handle to it. Everything in this whole chapter — grabbing elements, changing text, building lists, moving around — is you reaching into that tree with your hands. So before you touch anything, you need to be crystal-clear about *what* you're touching. That's this section's whole job: not a single method yet, just a rock-solid picture of the thing.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is the DOM, concretely — where does it live, and what shape does it have?
2. What is `document`, and how is it your way in?
3. What's the difference between a **node** and an **element** — and why does the tree have more nodes than you'd expect?
4. In what sense is the DOM **live**, and why does that word change everything about what JavaScript can do?
5. Why is the DOM **not the same thing** as the HTML file you wrote — and which one is DevTools showing you?

---

## What you're actually reaching into

> **You wrote an HTML file. The browser drew a page. Where's the tree, and what is it made of?**

The tree is not in your file. Your file is text on disk — a flat stream of characters, exactly what `curl` printed for you in Layer 3. The moment the browser *parsed* that text, it built something new: a structure in its own memory, made of **objects**, one per thing it found. That structure is the DOM, and its shape is the tree you drew.

"Made of objects" is the part that matters now, because you spent all of Part 1 learning objects. Every node in that tree is a JavaScript object — with properties you can read, properties you can set, and methods you can call. The `<h1>` in your file became an object with a `textContent` property holding `"My page"`, a `children` property, a `remove()` method, and a hundred others. The tree isn't a *picture* of objects; it *is* objects, wired parent-to-child. When people say "the DOM API," they mean the properties and methods hanging off these objects — and learning the DOM is really just learning your way around one big family of objects.

So the page you see on screen is a *rendering* of this object tree. The tree is the source of truth the browser paints from. Change the tree, and — this is the whole game — the picture changes to match.

---

## `document` — the handle to the root

> **The tree is objects in memory. How does your JavaScript get a grip on it?**

Through a global variable the browser hands you for free: **`document`**. It's always there, in every page, without you declaring it — the way `console` was always there. `document` *is* the tree — specifically your handle to its root and everything under it. Every reach into the page starts here.

Serve any page (Layer 1 muscle memory: `python3 -m http.server` in the folder, then open `localhost:8000`), open the console, and just type:

```js
document
```

The console prints the whole document back at you — you can expand it and click down through `html` → `body` → your elements, the exact tree from Layer 3, now clickable. A few properties are worth meeting immediately, because they're your standing entry points:

```js
document.title            // the text in the browser tab
document.body             // the <body> node — the object for your whole visible page
document.head             // the <head> node
document.documentElement  // the <html> node — the real root element
```

Type `document.body` and you get one node back — an object representing your `<body>`. That single object is the doorway to everything inside it, because from a node you can reach its children, and their children, all the way down. `document` is the trunk; every element you'll ever touch is reachable from it.

---

## Nodes vs elements — and the surprise in the tree

> **You keep hearing two words — "node" and "element." Are they the same thing?**

No, and the difference trips up everyone once. An **element** is a node, but not every node is an element.

A **node** is the general term for *anything* in the tree. There are several kinds, and three matter to you:

- **Element nodes** — the tags: `<h1>`, `<p>`, `<div>`, `<a>`. These are what you spend 95% of your time on.
- **Text nodes** — the actual text sitting inside elements. In `<p>Hello</p>`, the `"Hello"` is a *separate* text node, a child of the `<p>`. Text is not a property of the paragraph; it's its own leaf node.
- **Comment nodes** — your `<!-- ... -->` comments are in the tree too, as their own kind of node.

Here's the surprise, and it's a real one. Take this innocent markup:

```html
<ul>
  <li>Coffee</li>
  <li>Tea</li>
</ul>
```

How many children does the `<ul>` have? Your instinct says two — the two `<li>`s. But the browser also created **text nodes** for the whitespace: the newline-and-spaces between `<ul>` and the first `<li>`, between the two `<li>`s, and before `</ul>`. So the `<ul>` actually has **five** child *nodes*: text, `<li>`, text, `<li>`, text. The indentation you wrote for readability became real nodes in the tree.

This is why the DOM gives you *two* families of properties — one that counts *all* nodes (whitespace and all) and one that counts *only elements*:

```js
document.querySelector('ul').childNodes  // all of them — includes the whitespace text nodes
document.querySelector('ul').children    // only the element children — the two <li>s
```

The rule you'll internalize over this chapter: **when you mean tags, use the element-flavored properties** (`children`, `firstElementChild`, `nextElementSibling`). They skip the whitespace and give you what you actually pictured. We'll meet the whole set in the traversal section; for now just carry the fact that the tree has more nodes in it than your eye counts, and the reason is whitespace.

---

## "Live" — the word that changes everything

> **Fine, it's a tree of objects. So what? Why not just call it "the parsed HTML"?**

Because it's not frozen. The DOM is **live** — it can be modified while the page is open, and the instant you modify it, the browser re-renders to match. This is the single fact that makes JavaScript on the page worth anything.

Prove it to yourself right now — no code file, just the console on any page you've served:

```js
document.title = 'Changed by me';
```

Watch the browser tab. The text changed. You just reached into the live tree, set one property on the `document` object, and the browser repainted. Now do it to something visible:

```js
document.body.style.background = 'black';
```

The page goes black. You didn't reload. You didn't edit your file — your `.html` on disk is untouched, exactly as you wrote it. You reached into the *live tree the browser is holding in memory* and changed a property, and the picture followed.

Sit with that, because it reframes the entire job. In Layer 3, HTML was something you *wrote once* and the browser *read once*. Now the tree is something you can *keep editing* for as long as the page lives — in response to a click, a timer, data arriving from a server. A modal that opens, a validation error that appears, a list that grows when you add an item: every one of those is JavaScript changing the live tree, and the browser re-rendering. That's the plot of the rest of this chapter, and honestly of the rest of the frontend. The page is not a document you serve; it's a tree you keep reshaping.

---

## Your file is not the DOM — and DevTools proves it

> **You open DevTools' Elements panel and the markup shown isn't quite your file. Which one is the DOM, and which one is your HTML?**

This is the exact question Layer 3 left you with, and now you can nail it shut. There are **two different things**, and confusing them will waste hours of your life if you let it:

- **Your source file** — the text you wrote, the text the server sends, the thing **View Source** (`Ctrl+U`) shows you byte-for-byte. It never changes on its own. It is the *input* to the parser.
- **The live DOM** — the tree the browser built and has been holding and (maybe) modifying ever since. This is what **DevTools' Elements panel** shows you. It is the *current state* of the tree, right now.

They start out nearly identical for a fresh static page. They diverge the moment anything reshapes the tree — the forgiving parser silently repairing your broken markup (Layer 3), *or* JavaScript editing the tree after load. Run that `document.title = 'Changed by me'` again, then check: **View Source** still shows your original `<title>` (the server sent that; it's frozen), but the **Elements panel** shows the new title, because Elements is a live view of the tree, and you changed the tree.

So the durable rule, the one to write on the inside of your skull:

> **View Source is what you *wrote*. The Elements panel is what the browser *currently has*. When they disagree, the parser or your JavaScript changed the tree — and the Elements panel is telling the truth about the page as it is right now.**

This is why, all through Layer 3, the habit was *inspect first*. The Elements panel is not showing you your file; it's showing you the live tree — the same tree your JavaScript is about to start editing. When your code doesn't do what you expected, the Elements panel is where you go to see what the tree *actually* looks like after your code ran, versus what you thought you built.

---

## The mental model to keep

> **The DOM is a live tree of objects the browser built by parsing your HTML. It lives in the browser's memory, not in your file. `document` is your handle to its root. Every tag is an element node; text and comments are nodes too (which is why whitespace sneaks extra nodes into the tree). "Live" is the whole point: JavaScript can reshape the tree while the page is open, and the browser re-renders to match — so the page you see is just a picture of the tree's current state. Your source file is the frozen input; the DOM is the living result, and DevTools' Elements panel shows the latter.**

Hold that picture. Every method in the next four sections is just a way of doing one of three things to this tree: *find* a node, *change* a node, or *move between* nodes.

---

## Exercises — show me

Build these in a real page. Make a folder, drop in an `index.html` with a heading, a paragraph, and a short `<ul>` list, serve it with `python3 -m http.server`, open `localhost:8000`, and open the console (F12). Everything below is typed live in the console — no `.js` file needed yet.

1. **(Q2)** Type `document` and expand it. Then type `document.body`, `document.title`, and `document.documentElement`. Tell me in plain words what each one hands back and how they relate on the tree.

2. **(Q1, Q4)** Change `document.title` to something new and point at the browser tab. Then set `document.body.style.background = 'black'`. Show me the page reacting **without a reload**, and tell me what, exactly, you changed — and what you did *not* change.

3. **(Q3)** On your `<ul>`, compare `document.querySelector('ul').childNodes` with `document.querySelector('ul').children`. Show me the two different counts, and explain where the extra nodes in `childNodes` came from. (Hint: look at how your HTML is indented.)

4. **(Q5)** Reload the page (this throws away your console changes and rebuilds the tree from the file). Now change `document.title` again in the console. Open **View Source** (`Ctrl+U`) and the **Elements** panel side by side. Show me that they now disagree about the title, and tell me which one is your file and which one is the live tree — and why each says what it says.

5. **(Q3, Q4)** In one or two sentences each, and in your own words: (a) why is a text node a *separate* node from the element that contains it? (b) what does the word "live" buy you that a frozen parsed file wouldn't?
