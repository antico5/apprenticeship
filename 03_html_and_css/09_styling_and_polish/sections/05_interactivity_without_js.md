# Interactivity without JavaScript — how far the declarative web goes

*Part of Layer 3 — The Web's Materials · Chapter 9: Styling & Polish · reading time ~30–40 min · build every example in real files.*

This whole unit has run on a promise: no JavaScript, and where a page would need it, we say so and move on. Time to make that boundary *precise*. Because the surprising truth is that HTML and CSS alone give you a real interaction system — states that respond to hovering, focusing, clicking, checking, and even to whether a form field's contents are valid — plus one genuinely interactive HTML element that needs no script at all. Sites ship real functionality on nothing more.

Knowing exactly where this territory ends matters for two reasons. Practically: everything CSS can do, CSS does faster, more reliably, and with free accessibility compared to a script. Pedagogically: when JavaScript arrives in the next layer, you should know *precisely* what problem it exists to solve — not "interactivity" vaguely, but the specific wall this leaf walks you up to.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the state pseudo-classes, and what's the trap with `:hover` on touch screens?
2. What's the difference between `:focus` and `:focus-visible`, and why is `:focus-visible` the modern answer to the old "ugly focus ring" fight?
3. How do `:checked` and sibling selectors build a styled toggle with zero JS — and why is that technique labeled *clever but fragile*?
4. How do `:valid`/`:invalid` give live form feedback without a line of script, and what timing problem does `:user-invalid` fix?
5. What do `<details>`/`<summary>` give you natively, and how do you style them into a real FAQ?
6. Where exactly is the line — which interactions are honestly CSS's, and which belong to JavaScript?

---

## The state pseudo-classes — CSS reacts

You've been using pseudo-classes since chapter 5 (`:hover`) and leaned on them through this chapter (`:active` in leaf 4, `:focus-visible` in leaf 3). Here's the family portrait — because together they form a genuine *interaction system*: the browser tracks what the user is doing to each element, and these selectors let your CSS respond to it, live, with no script anywhere.

> **`:hover` works beautifully on your laptop. What happens on a phone?**

Nothing — there is no hover on a touch screen. No pointer floats over the glass; a finger is either touching (that's `:active`-ish territory) or absent. Phone browsers fake hover on tap in inconsistent, sticky ways, but the design rule is absolute: **hover may *enhance*, never *gate*.** A hover state that darkens a button: enhancement, fine. Revealing a delete button, a menu, or any *essential* control only on hover: broken for every touch user — half or more of your traffic. Chapter 8 taught you to design mobile-first; this is that discipline applied to interaction.

> **`:focus` styling is an accessibility requirement (chapter 3), but designers used to fight it: "remove that ugly ring when I *click* the button." Both sides had a point. What resolved it?**

The old situation: `:focus` matches however focus arrived — Tab key *or* mouse click. Keyboard users *need* the visible ring (it's their cursor); mouse users just clicked the thing and the ring looks like noise. For years, designers stripped it (`outline: none` — the crime chapter 3 warned you about) and keyboard users navigated blind.

`:focus-visible` is the resolution: it matches only when the *browser* judges the focus indicator should be visible — in practice, keyboard-driven focus yes, mouse click no. Both sides win, nobody ships `outline: none`:

```css
:focus-visible {
  outline: 3px solid var(--color-primary);   /* outline: leaf 3 — no layout shift */
  outline-offset: 2px;
}
```

That's your site-wide focus style, styled once, satisfied forever. Round out the family: `:active` — the press-in-progress (leaf 4's button-press lives there) — and `:disabled`, which matches form controls carrying the HTML `disabled` attribute from chapter 4:

```css
button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

---

## :checked — state you can borrow

> **A checkbox is a native control that remembers a yes/no state, with zero JavaScript. Can other elements' styling *depend* on that state?**

Yes — and this is the cleverest trick in the leaf. `:checked` matches a checked checkbox or radio. Combine it with the sibling combinators you met in chapter 5 (`+` next sibling, `~` any later sibling), and *other elements* can restyle based on the checkbox's state. That's the entire mechanism behind pure-CSS custom toggles:

```html
<input type="checkbox" id="darkToggle" class="toggle-input">
<label for="darkToggle" class="toggle-track">
  <span class="toggle-thumb"></span>
</label>
```

```css
.toggle-input {
  position: absolute;        /* moved aside, NOT display:none —      */
  opacity: 0;                /* it must stay focusable and clickable  */
}
.toggle-track {
  display: inline-block;
  width: 3rem; height: 1.6rem;
  background: var(--color-border);
  border-radius: 999px;      /* the pill — leaf 3 */
  transition: background-color 150ms ease-out;
}
.toggle-thumb {
  display: block;
  width: 1.2rem; aspect-ratio: 1;
  margin: 0.2rem;
  background: white;
  border-radius: 50%;
  transition: transform 150ms ease-out;
}
.toggle-input:checked + .toggle-track {
  background: var(--color-primary);
}
.toggle-input:checked + .toggle-track .toggle-thumb {
  transform: translateX(1.4rem);   /* leaf 4: transform, not `left` */
}
.toggle-input:focus-visible + .toggle-track {
  outline: 3px solid var(--color-primary);
  outline-offset: 2px;
}
```

Read the load-bearing line slowly: *"when the input is checked, restyle the track that immediately follows it."* The real checkbox still does everything — keyboard toggling, the label association from chapter 4, form submission — you've only reskinned it. Click the label: the thumb slides, no script in sight.

Now the honest label: **clever, but fragile.** It works *only* if the HTML keeps that exact shape — input immediately before label, sibling relationship intact; one refactor that wraps the input in a `<div>` silently kills it. Hiding the input wrong (`display: none`) silently breaks keyboard access. And the technique's extended family — checkbox-driven hamburger menus, pure-CSS tabs — abuses a form control to smuggle page-state, which costs you the semantics chapter 3 taught you to protect (a screen reader announces your menu button as a checkbox, because it *is* one). Learn the mechanism once, respect it, and recognize that at the hamburger-menu level of ambition, the honest tool is the next layer's.

---

## :valid and :invalid — the form talks back

> **Chapter 4 gave your inputs validation rules — `required`, `type="email"`, `minlength`. The browser is *already* evaluating them as the user types. Can your CSS see the verdict?**

Live, on every keystroke: `:valid` and `:invalid` match according to those chapter 4 constraints — no script.

```css
input:invalid { border-color: var(--color-danger); }
input:valid   { border-color: var(--color-success); }
```

Type half an email address and the border is red; complete it and the border flips. It's genuinely impressive for two lines — but ship it like that and you'll notice the flaw immediately: a `required` empty field is *invalid on page load*, so the user is greeted by a wall of red before touching anything. Getting scolded before you've begun is terrible manners. The precise fix, one line: **`:user-invalid`** matches only after the user has actually *interacted* with the field — the modern, correct timing for exactly this (style `:user-invalid` red rather than `:invalid`). Full validation UX — custom messages, checking with a server whether a username is taken — is JavaScript territory; the *visual layer* of validity is already yours.

---

## details/summary — the interactive element HTML shipped

> **An FAQ where each question expands its answer on click. Surely *that* needs JavaScript?**

It doesn't — HTML has a native disclosure widget, and it's the most underused element in the language:

```html
<details>
  <summary>Do you work with clients outside the US?</summary>
  <p>Yes — we work fully remote and overlap with US time zones.</p>
</details>
```

Click the summary: it opens. Click again: closed. Keyboard accessible, screen-reader announced, zero script — the browser owns the state. The `open` attribute reflects and controls it: present when expanded, and you can write `<details open>` to start expanded (DevTools live view: watch the attribute appear and vanish as you click — the state is sitting right there in the DOM).

Styling: the summary's default triangle is the `::marker` pseudo-element. Restyle or remove it (`summary::marker { content: ""; }`) and supply your own indicator — the classic move is a chevron that rotates when open, and every piece of that is this chapter:

```css
details {
  border: 1px solid var(--color-border);
  border-radius: 8px;
  padding: var(--space-3);
}
summary {
  cursor: pointer;
  font-weight: 600;
  list-style: none;            /* also clears the marker in most browsers */
}
summary::after {
  content: "▾";
  float: right;
  transition: transform 200ms ease-out;   /* leaf 4 */
}
details[open] summary::after {
  transform: rotate(180deg);              /* attribute selector — chapter 5 */
}
```

Stack several and you have a real FAQ — accessible, styleable, done. When someone reaches for a JS accordion library for a simple FAQ, this element is the two-line rebuttal.

Two curiosities to round out the territory, then the honest line. **`:target`**, one paragraph: it matches the element whose `id` is in the URL's fragment — visit `page.html#pricing` and `#pricing` matches `:target`. People have built entire tab systems and modals on it; in practice it hijacks the URL and the back button for UI state, and the honest daily use is small: highlighting the section a user jumped to (`:target { background: var(--color-primary-faint); }`). It exists; it's rarely right. And one line: `html { scroll-behavior: smooth; }` makes those same in-page jumps glide instead of teleport (and yes — `prefers-reduced-motion` applies; your leaf 4 block should cover it).

---

## The line — what's honestly CSS's, and what's JavaScript's

> **So where exactly does the territory end?**

Here's the map. The left column is *this unit*; the right column is *why the next layer exists*:

| Interaction | Pure HTML+CSS? | The honest answer |
|---|---|---|
| Hover/press feedback | ✅ | `:hover`, `:active` + transitions (leaf 4) |
| Visible keyboard focus | ✅ | `:focus-visible` + `outline` |
| Disabled styling | ✅ | `:disabled` |
| Styled checkbox/toggle | ✅ | `:checked` + sibling selector — clever-but-fragile |
| Live valid/invalid field styling | ✅ | `:invalid` / `:user-invalid` |
| FAQ / disclosure | ✅ | `<details>`/`<summary>` — native and accessible |
| Smooth in-page scrolling | ✅ | `scroll-behavior: smooth` |
| Dark mode following OS | ✅ | `prefers-color-scheme` + tokens (leaf 2) |
| Dropdown menu **on click** | ❌ JS | Open/close state + close-on-outside-click + Escape + focus management |
| Modal dialog | ❌ JS | Focus trapping, Escape, restoring focus on close |
| Tabs | ❌ JS | Selection state + proper keyboard pattern + ARIA wiring |
| Carousel | ❌ JS | Timers, gestures, position state |
| Hamburger menu | ❌ JS | Real open/close state with accessible semantics (the `:checked` hack sacrifices them) |
| Custom validation messages / async checks | ❌ JS | Logic and data, not styling |
| Dark-mode **toggle button** | ❌ JS | User choice that must persist — state + storage |

Read the ❌ column again and notice what every entry has in common: **arbitrary state, logic, and persistence.** CSS can *reflect* states the browser already tracks (hovered, focused, checked, valid, open); it cannot *invent* a new piece of state, decide when it changes, or remember it for later. That — precisely that — is the wall. The next layer's language exists on the other side of it.

---

## The mental model to keep

> **CSS reacts to states the browser owns; JavaScript creates states of its own.** The pseudo-classes are hooks into browser-tracked state — pointer (`:hover`, cautiously — touch has none), focus (`:focus-visible`), form facts (`:checked`, `:disabled`, `:user-invalid`) — and `<details>` is the one element that owns open/closed all by itself. Everything on the near side of that line, do *here*: cheaper, faster, accessible by default. Everything past it, don't fake — name it as the next layer's job and move on.

---

## Exercises — show me

All in `~/web/` (the FAQ can join a real page — the capstone will want it).

1. **(Q1)** Show me one hover *enhancement* on your site, then open the site in DevTools' device emulation (chapter 8) and demonstrate the hover is unreachable by touch. State the rule: what may hover never be used for?
2. **(Q2)** With your site-wide `:focus-visible` style in place: Tab through the page (ring appears), then click the same buttons with the mouse (no ring). Explain in two sentences what `:focus-visible` decided and why plain `:focus` made designers and keyboard users enemies.
3. **(Q3)** Build the pure-CSS toggle switch: hidden-but-focusable checkbox, pill track, sliding thumb, `:checked + ` sibling styling, and a `:focus-visible` ring on the track. Prove it works by keyboard alone (Tab, Space). Then break it while I watch — wrap the input in a `<div>` — and explain why it died and why this technique is "clever but fragile."
4. **(Q4)** On your chapter 4 contact form: style `:user-invalid` red and `:valid` green. Reload — show me nobody is scolded on load — then type half an email, tab out, watch it go red, finish it, watch it heal. One sentence: what would custom error *messages* need?
5. **(Q5)** Build a 4-question FAQ with `<details>`/`<summary>`: styled cards from your tokens, custom rotating chevron, first question `open` by default. Show me it working with the keyboard and show me the `open` attribute toggling live in DevTools.
6. **(Q6)** Close the unit's boundary, out loud: I name interactions — dropdown on click, styled checkbox, modal, FAQ, live invalid-email highlight, carousel — and you sort each onto the right side of the line *with the reason* (which state, who owns it). This is the checkpoint conversation for the whole no-JS promise.
