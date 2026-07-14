# Chapter 2 — Events & interactivity

Part of [Part 2 — JavaScript in the Browser & Node](../index.md).

Chapter 1 handed you a live tree and the power to change it: select an element, rewrite its text, add a class, create a node, delete one. But every change you made, *you* triggered — by running code. A page that only changes when the programmer types commands isn't interactive; it's a slideshow you operate from backstage. The missing half is the **user**: the click, the keystroke, the submit. **Events** are how the browser hands control to them, and this chapter is where your pages start reacting to a human instead of to you.

It's also collection day. All through [Layer 3](../../../03_html_and_css/index.md) you wrote IOUs — the modal, the tabs, the hamburger, the live validation, the custom error messages — and stamped each one *"that's JavaScript's job."* The [boundary leaf](../../../03_html_and_css/09_styling_and_polish/sections/05_interactivity_without_js.md) even drew you a table of exactly which interactions live on this side of the line and *why*. Every ❌-JS row in that table, you now have the tools to build. This chapter builds them.

And then, in the last leaf, it turns on you. You'll notice that every interaction you built shares one aching shape — a piece of state you must shove into the DOM by hand, everywhere, on every change — and you'll feel, in your own fingers, the exact problem the next layer's first framework exists to abolish. That's not a detour; that's the whole point of building the raw version first.

Build everything in a page you **serve** (the local server and `<script>` tag from chapter 1) — real events need a real browser.

## Sections

1. [Event listeners — the browser calls you back](./sections/01_event_listeners.md) — `addEventListener`, the event object, the common events (`click`, `input`, `change`, `submit`, `keydown`), the handler as a callback, why you can't remove an anonymous one, and `this` vs `event.target` inside a handler.
2. [Bubbling & delegation — the event travels](./sections/02_bubbling_and_delegation.md) — capture → target → bubble; `event.target` vs `currentTarget`; **event delegation** (one listener on a parent for children that don't exist yet); and the different jobs of `preventDefault` and `stopPropagation`.
3. [Forms in JavaScript — taking over the submit](./sections/03_forms_in_js.md) — intercepting `submit` with `preventDefault` (the Layer 3 forms payoff); reading values and `FormData`; **live validation in JS** (the custom messages Layer 3 said were ours); and showing errors by toggling classes.
4. [Building the deferred interactions](./sections/04_building_interactions.md) — the concrete payoff: a **modal** (backdrop, Escape, focus), **tabs** (selection + ARIA + arrows), an **accordion** (and when `<details>` still wins), and a **hamburger** toggle (`classList` + `aria-expanded`) — each start to finish, no library.
5. [State by hand — the pain that names React](./sections/05_state_by_hand.md) — keep a `state` object, re-sync the DOM by hand after every change; build a counter and a todo where you keep UI = f(state) yourself; name every way it hurts; and meet, by feel, the exact problem **React** exists to solve.

## What's deliberately *not* here

- **React, or any framework.** Leaf 5 walks you straight up to the wall React is built on and names it out loud — but you keep syncing the DOM by hand through the end of this chapter. Feeling the tax is the prerequisite; you meet the relief in [Layer 5](../../../index.md).
- **`fetch` and talking to servers.** You'll intercept form submissions here and take control *on the page*; actually sending the data to a server is the [next chapter](../03_fetch_and_browser_apis/index.md). Leaf 3 stops precisely at `event.preventDefault()` on purpose.
- **Accessibility as a discipline.** You'll wire the specific ARIA each component needs (`aria-expanded`, `aria-selected`, focus restoration) because it's *part of building the thing right* — but the full keyboard-interaction specs and the ARIA authoring practices are a reference you'll grow into, not a syllabus here.
- **Animation libraries and gesture handling.** Carousels, drag-and-drop, spring physics — real JS interaction work, but past this chapter's job of paying off the Layer 3 boundary with the core event model.
