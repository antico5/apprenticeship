*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 2: Events & interactivity · reading time ~35–40 min · build every example in a real page.*

# Building the deferred interactions

This is the leaf the entire HTML/CSS unit was pointing at. Go back and reread the closing table of the [boundary leaf](../../../../03_html_and_css/09_styling_and_polish/sections/05_interactivity_without_js.md) — the one that sorted every interaction onto the CSS side or the JavaScript side of the line. Every ❌-JS row named a specific reason it couldn't be done with styling alone: *"open/close state,"* *"focus trapping, Escape, restoring focus,"* *"selection state + proper keyboard pattern + ARIA,"* *"real open/close state with accessible semantics."* You now have every tool those rows demanded — listeners (leaf 1), delegation (leaf 2), `classList` and ARIA attributes (chapter 1). So we collect the debts, one component at a time, each start to finish, no library.

Watch for the shape they share. By the fourth build you should see it coming before you write it: a small piece of **state**, and code that pushes that state into the DOM — a class here, an ARIA attribute there. Hold that observation; the next leaf is entirely about it.

---

## Questions you'll be able to answer

Read with these in mind. By the end you should be able to answer each one in your own words — and in the exercises, prove it in a served page.

1. How do you build a modal — open, close, backdrop, Escape — and manage focus like the table demanded?
2. How do you build tabs with real selection state, ARIA, and arrow-key movement?
3. How do you build an accordion in JS — and when should you *not*, because `<details>` still wins?
4. How do you build a hamburger toggle with `classList` and a correct `aria-expanded`?

---

## The modal — state, backdrop, Escape, and focus

> **The table's hardest row: a dialog that opens over the page, closes on the X, on a backdrop click, and on Escape — and puts focus where it belongs. What does each of those require?**

Structure first — a hidden dialog and a backdrop, both driven by the `hidden` property from chapter 1:

```html
<button id="open-modal">Book a call</button>
<div id="backdrop" class="backdrop" hidden></div>
<div id="modal" class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title" hidden>
  <h2 id="modal-title">Book a call</h2>
  <p>We'll email you a scheduling link.</p>
  <button class="modal-close">Close</button>
</div>
```

The behaviour is four listeners around two functions, plus the one piece the table stressed twice — **focus**: remember who opened the modal, move focus inside on open, and *restore* it on close so a keyboard user isn't dumped at the top of the page.

```js
const openBtn = document.querySelector('#open-modal');
const modal = document.querySelector('#modal');
const backdrop = document.querySelector('#backdrop');
const closeBtn = modal.querySelector('.modal-close');
let lastFocused = null;

function openModal() {
  lastFocused = document.activeElement;   // who opened us — remember for restoration
  modal.hidden = false;
  backdrop.hidden = false;
  closeBtn.focus();                        // move focus INTO the dialog
}

function closeModal() {
  modal.hidden = true;
  backdrop.hidden = true;
  if (lastFocused) lastFocused.focus();    // restore focus to the trigger — the table's requirement
}

openBtn.addEventListener('click', openModal);
closeBtn.addEventListener('click', closeModal);
backdrop.addEventListener('click', closeModal);          // click outside closes
document.addEventListener('keydown', (event) => {        // Escape closes
  if (event.key === 'Escape' && !modal.hidden) closeModal();
});
```

Four ways to close, one to open, and focus that travels correctly — that's the row, built. The `event.key === 'Escape'` check is the exact prediction you made back in leaf 1.

Now the honest part, in the spirit of pain-before-abstraction. What you built is *good* but not *complete*: a fully correct modal also **traps** focus (Tab from the last element should cycle to the first, not escape to the page behind), and that's fiddly to hand-roll. This is precisely why the browser grew a native element for it — `<dialog>` with `dialog.showModal()` gives you the backdrop, Escape, focus-move, focus-trap, and focus-restore *for free*. In real work you'd reach for `<dialog>`. We built the manual version anyway, because now you know exactly what `showModal()` is doing for you — it's not magic, it's these listeners plus the trap you can now imagine writing. That's the tower's whole method: feel the raw version, *then* accept the tool.

---

## Tabs — one source of truth, ARIA, and arrow keys

> **A tab strip: click a tab, its panel shows and the others hide, and exactly one is selected at a time. What's the state, and what does "proper keyboard pattern" mean?**

The state is a single fact: **which tab is active.** Everything visible — which panel shows, which tab looks selected, which is reachable by Tab — is *derived* from that one fact. So write one function that takes the active index and makes the whole DOM agree with it:

```html
<div role="tablist" aria-label="Plans">
  <button role="tab" aria-selected="true"  aria-controls="p1" id="t1">Starter</button>
  <button role="tab" aria-selected="false" aria-controls="p2" id="t2" tabindex="-1">Pro</button>
</div>
<div role="tabpanel" id="p1" aria-labelledby="t1">Starter details…</div>
<div role="tabpanel" id="p2" aria-labelledby="t2" hidden>Pro details…</div>
```

```js
const tablist = document.querySelector('[role="tablist"]');
const tabs = [...tablist.querySelectorAll('[role="tab"]')];
const panels = tabs.map((tab) => document.querySelector(`#${tab.getAttribute('aria-controls')}`));

function selectTab(index) {
  tabs.forEach((tab, i) => {
    const isActive = i === index;
    tab.setAttribute('aria-selected', String(isActive)); // ARIA the screen reader reads
    tab.tabIndex = isActive ? 0 : -1;                     // only the active tab is Tab-reachable
    panels[i].hidden = !isActive;                          // show one panel, hide the rest
  });
  tabs[index].focus();
}

tablist.addEventListener('click', (event) => {           // delegation (leaf 2)
  const tab = event.target.closest('[role="tab"]');
  if (!tab) return;
  selectTab(tabs.indexOf(tab));
});

tablist.addEventListener('keydown', (event) => {         // arrow keys — the "proper pattern"
  const current = tabs.indexOf(document.activeElement);
  if (event.key === 'ArrowRight') selectTab((current + 1) % tabs.length);
  if (event.key === 'ArrowLeft')  selectTab((current - 1 + tabs.length) % tabs.length);
});
```

`selectTab` is the whole component: give it an index, and it rewrites `aria-selected`, `tabIndex`, and `hidden` across every tab and panel so the DOM tells one consistent story. The click handler and the arrow-key handler don't manipulate the DOM themselves — they just compute the new active index and hand it to `selectTab`. That "one function that re-derives the UI from one piece of state" is the same shape as the modal, larger — and it is *exactly* the shape leaf 5 is about to make you feel the weight of.

---

## The accordion — and knowing when not to build it

> **Sections that expand and collapse. But Layer 3 already gave you `<details>`/`<summary>` for free, accessible, zero script. So when is building one in JS the *right* call, not a reinvented wheel?**

Straight answer, and it pays off the boundary leaf precisely: **for a plain FAQ, don't build this. Use `<details>`.** It's native, accessible, and the boundary leaf already showed you how to style it into a real disclosure widget. Reaching for JS there is rebuilding a wheel the browser ships round.

You build a JS accordion only when you need something `<details>` *can't* do — and the most common such need is **single-open**: opening one section closes the others. That's not a property of any one section; it's *shared state across all of them*, which is the exact wall the boundary leaf said CSS can't climb ("it cannot invent a new piece of state… decide when it changes"). So the JS earns its place. Delegation on the container, `aria-expanded` on each trigger:

```js
const accordion = document.querySelector('#accordion');

accordion.addEventListener('click', (event) => {
  const trigger = event.target.closest('.accordion-trigger');
  if (!trigger) return;

  const panel = document.querySelector(`#${trigger.getAttribute('aria-controls')}`);
  const wasOpen = trigger.getAttribute('aria-expanded') === 'true';

  accordion.querySelectorAll('.accordion-trigger').forEach((t) => {   // single-open: close all
    t.setAttribute('aria-expanded', 'false');
    document.querySelector(`#${t.getAttribute('aria-controls')}`).hidden = true;
  });

  if (!wasOpen) {                                                      // then open the one clicked
    trigger.setAttribute('aria-expanded', 'true');
    panel.hidden = false;
  }
});
```

Same shape again: `aria-expanded` is the state, `hidden` is the DOM reflecting it. The lesson isn't only "here's an accordion" — it's the judgment: **build the JS version only when the interaction needs state that HTML can't hold.** Knowing when *not* to reach for JavaScript is as professional as knowing how to write it.

---

## The hamburger — the one that redeems Layer 3's honest compromise

> **The boundary leaf built a hamburger with the `:checked` hack and then confessed it "sacrifices semantics" — a screen reader announces your menu as a checkbox, because it *is* one. This is the redemption. How do we do it right?**

With a real `<button>` and an honest `aria-expanded` — the accessible semantics the CSS hack had to trade away:

```html
<button id="nav-toggle" aria-expanded="false" aria-controls="primary-nav">Menu</button>
<nav id="primary-nav" class="nav"><!-- links --></nav>
```

```js
const toggle = document.querySelector('#nav-toggle');
const nav = document.querySelector('#primary-nav');

toggle.addEventListener('click', () => {
  const isOpen = nav.classList.toggle('open');            // toggle returns the new state
  toggle.setAttribute('aria-expanded', String(isOpen));   // keep ARIA truthful
});

document.addEventListener('keydown', (event) => {         // Escape closes and returns focus
  if (event.key === 'Escape' && nav.classList.contains('open')) {
    nav.classList.remove('open');
    toggle.setAttribute('aria-expanded', 'false');
    toggle.focus();
  }
});
```

That's the whole thing, and it's the exact two ingredients the task of a hamburger comes down to: **`classList` drives the visual open/close (CSS still owns the animation), and `aria-expanded` keeps the truth available to assistive tech.** `classList.toggle('open')` conveniently *returns* whether the class is now present, so one line flips the visuals and the next feeds that same boolean to ARIA — the state told, once, in two places. Because the trigger is a genuine `<button>`, a screen reader announces "Menu, collapsed / expanded" correctly — the semantics Layer 3 had to sacrifice, handed back. That is the difference between the clever-but-fragile CSS trick and the honest tool, and you just built the honest tool.

---

## The mental model to keep

> **Every interactive component is the same organism: a small piece of state, and code that pushes that state into the DOM — a class for the eyes (CSS owns the look), an ARIA attribute for the screen reader, `hidden`/focus for the interaction.** Open/closed, which-tab, which-section-open — name the state, write one path that makes the DOM agree with it, and route every event through that path instead of poking the DOM ad hoc. Two more disciplines that separate a real component from a demo: **keep ARIA truthful** on every change (a lying `aria-expanded` is worse than none), and **know when the browser already ships the thing** — `<dialog>` for modals, `<details>` for FAQs — so you only hand-build when the interaction needs state the platform can't hold.

---

## Exercises — show me

All in a served page — extend your `~/web/` site. Test each with the keyboard *and* check the ARIA live in DevTools.

1. **(Q1)** Build the modal: opens on a button, closes on the X, on a backdrop click, and on Escape. Prove focus moves *into* it on open and *back to the trigger* on close. Then tell me, in one sentence each, what `<dialog>`'s `showModal()` would still do that your hand-built version doesn't.
2. **(Q2)** Build the tabs with `selectTab(index)` as the single source of truth. Show me clicking *and* Left/Right arrows both working, exactly one panel visible at a time, and `aria-selected` flipping in DevTools. Point to the one variable that is the whole component's state.
3. **(Q3)** Build the **single-open** accordion. Then argue the judgment call out loud: build the same FAQ with `<details>` beside it, and tell me which interaction forced the JS version and why `<details>` couldn't express it.
4. **(Q4)** Build the hamburger with a real `<button>`, `classList.toggle`, and a truthful `aria-expanded` (plus Escape-to-close). Open a screen reader or the DevTools accessibility panel and show me it's announced as a button that expands — then say, in one sentence, what the Layer 3 `:checked` version got announced as and why that matters.
5. **(Q1–Q4)** Across all four, name the shared shape in your own words: what is "the state" in each, and what does each component do to the DOM every time that state changes? (Keep this answer — the next leaf builds on it.)
