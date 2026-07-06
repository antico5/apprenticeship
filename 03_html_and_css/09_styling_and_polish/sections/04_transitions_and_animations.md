# Transitions & animations — motion with restraint

*Part of Layer 3 — The Web's Materials · Chapter 9: Styling & Polish · reading time ~30–40 min · build every example in real files.*

Hover over a button on any site you respect. It doesn't *snap* to its hover color — it eases there, in a fraction of a second, and eases back when you leave. Now hover over a button on your `~/web/` site: snap. On. Off. Like a light switch. That instant teleport between states is one of the clearest tells of hand-rolled beginner CSS, and the fix is one line.

But this leaf is only half about the how. Motion is the easiest thing in CSS to overdo, and an over-animated page is worse than a static one. So alongside `transition` and `@keyframes` you'll learn the professional discipline: what to animate, how fast, and when the answer is *don't*.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What do the parts of a `transition` declaration mean — and why does it belong on the **base rule**, not on `:hover`?
2. Why do professionals animate only `transform` and `opacity`, and not `width`, `top`, or `margin`?
3. What's the easing intuition — when `ease-out`, when `ease-in-out`?
4. How do the hover-lift and button-press patterns work, and how do they connect to leaf 3's elevation scale?
5. When does `transition` stop being enough, and how do `@keyframes` + `animation` build a spinner and a fade-in?
6. What is `prefers-reduced-motion`, and why is honoring it non-negotiable?
7. What are the three motion principles — fast, purposeful, consistent?

---

## transition — the one-line upgrade

> **The browser is already changing the button's color on hover. How do you tell it: don't jump — *travel*?**

Declare the property as *transitionable*, and every future change to it animates:

```css
button {
  background-color: var(--color-primary);
  transition: background-color 200ms ease-out;
  /*          what              how-long  how  (+ optional delay at the end) */
}
button:hover {
  background-color: var(--color-primary-dark);
}
```

Four slots: the **property** to watch, the **duration**, the **timing function** (the speed curve — next section), and an optional **delay**. You can list several: `transition: background-color 200ms ease-out, box-shadow 200ms ease-out;`. You'll also see `transition: all 200ms` in the wild — convenient, but it animates things you didn't intend (including layout shifts you'd rather have be instant); naming properties is the professional habit.

> **Why on `button` and not on `button:hover`? It's the hover state I'm animating…**

This is *the* classic mistake, so slow down here. A `transition` declaration only applies **while the rule that carries it applies**. Put it on `:hover` only, and: mouse *enters* → `:hover` rule active → transition exists → smooth. Mouse *leaves* → `:hover` rule gone → **transition gone with it** → the way back snaps. Half your animation missing, and it's the half that makes motion feel finished. On the **base rule**, the transition is always in force, and *both* directions ease. (The asymmetry is occasionally used deliberately — fast in, slow out — but that's a choice you make after mastering the rule, not a bug you ship before knowing it.)

---

## What to animate — the two-property rule

> **`transition` will happily animate `width`, `margin`, `top`… so why do professionals animate almost exclusively `transform` and `opacity`?**

The short version (the full rendering story belongs to a later layer): when you animate `width` or `margin` or `top`, the browser must re-run **layout** — recomputing the position of the element *and everything it pushes around* — on every frame, sixty times a second. That's the expensive machinery from chapter 6 (the box model, document flow) being re-executed continuously, and on a mid-range phone it stutters. `transform` and `opacity` are different: they move, scale, rotate, or fade the *already-rendered* element without touching layout — nothing else on the page needs recomputing, and the work happens on the GPU's fast path.

So the rule of thumb that will serve you for years: **animate `transform` and `opacity`; treat everything else as a special case needing justification.** Conveniently, `transform` can fake most of what you'd want the expensive properties for:

```css
transform: translateY(-4px);   /* moves — without touching `top` or layout   */
transform: scale(1.05);        /* grows — without touching width/height      */
transform: rotate(180deg);     /* spins                                       */
transform: translateY(-4px) scale(1.02);  /* combine in one declaration —
                                              separate `transform:` lines would overwrite each other */
```

One paragraph on `transform-origin` while we're here: scales and rotations pivot around the element's **center** by default. `transform-origin` moves the pivot — `top left`, `bottom center`, any point. A dropdown that grows from the button it belongs to (`transform-origin: top`) feels attached; one scaling from its center feels like it's inflating out of nowhere. Small property, real difference.

---

## Easing — nothing real moves linearly

> **Same movement, same duration — `linear` feels robotic, `ease-out` feels natural. What's happening?**

Timing functions shape *acceleration*. Real objects don't travel at constant speed, so `linear` reads as mechanical (its honest use: spinners and progress, where constant speed is the point). The two you'll use daily, with the intuition to pick between them:

- **`ease-out`** — starts fast, lands gently. For things **entering or responding**: hover states, elements appearing. The instant start makes the interface feel like it reacted *immediately*; the soft landing keeps it from feeling abrupt. Default for most UI feedback.
- **`ease-in-out`** — accelerates, cruises, decelerates. For things **moving between places** on screen — like watching a whole journey rather than an arrival.

(`ease-in` — slow start, fast end — is mostly for *exits*, and honestly rare. And `cubic-bezier(...)` lets you author fully custom curves; know it exists, one line, move on.)

---

## The two patterns — lift and press

> **You have elevation tokens from leaf 3 and transitions from this leaf. What do they build together?**

The two most-used micro-interactions on the web. First, the **hover-lift** — the card physically rises toward you, shadow deepening to agree with the new height:

```css
.card {
  box-shadow: var(--shadow-1);
  transition: transform 200ms ease-out, box-shadow 200ms ease-out;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-2);
}
```

Note what makes it *coherent* rather than decorative: the movement and the shadow tell the same physical story — leaf 3's elevation scale in motion. A card that lifts without its shadow changing looks like a glitch; shadow deepening without movement looks like a stain. Together: an object rising.

Second, the **button-press** — the inverse, on the `:active` state (the moment the pointer is actually down — leaf 5 formalizes these state selectors):

```css
button {
  transition: transform 100ms ease-out;
}
button:active {
  transform: translateY(1px) scale(0.98);
}
```

The button gives, like a physical key. Feedback in ~100ms, cheap, and it makes every click *feel* registered. These two patterns, applied consistently, deliver most of the "this site feels good" effect users can't articulate.

---

## @keyframes — when there's no state change to ride

> **A transition needs a before and an after — some property changing. A loading spinner just… spins, forever, unprovoked. What drives that?**

An **animation**: a named choreography you define once with `@keyframes`, then attach to elements. Where transitions *react* to state changes, animations run on their own schedule — multiple steps, infinite loops, no trigger required.

```css
@keyframes spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}

.spinner {
  width: 2rem;
  aspect-ratio: 1;
  border: 3px solid var(--color-border);
  border-top-color: var(--color-primary);   /* one colored arc on a gray ring */
  border-radius: 50%;                        /* leaf 3: square + 50% = circle  */
  animation: spin 800ms linear infinite;
  /*         name duration timing  iteration-count */
}
```

The `animation` shorthand's core slots: **which** keyframes, **how long** one cycle takes, the **timing function** (`linear` — a spinner must not throb), and **how many times** (`infinite`, or a number). And notice what's rotating: `transform`. The two-property rule governs keyframes too.

Second pattern, the subtle **fade-in** for content appearing on load — using percentage keyframes, the general form:

```css
@keyframes fade-in {
  0%   { opacity: 0; transform: translateY(8px); }
  100% { opacity: 1; transform: translateY(0); }
}

.hero > * { animation: fade-in 400ms ease-out; }
```

Runs once per page load, four hundred milliseconds, barely conscious — the page *arrives* instead of popping. That's the level of drama to aim for. (JavaScript boundary, one line: triggering animations on scroll, on click, or in reaction to data is Layer 4's job — CSS animations run on load or on state selectors, and that's it.)

---

## prefers-reduced-motion — the media query that disables your fun

> **Some users get dizzy, nauseated, or migraines from interface motion — vestibular disorders are common, not edge-case. Their OS has a switch for it. Do you listen?**

Yes. Always. This is not a style opinion; it's the accessibility baseline (chapter 3's contract) applied to motion, and it arrives through chapter 8's mechanism — a preference media query, like `prefers-color-scheme` in leaf 2:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

That blanket rule effectively zeroes all your motion for users who asked — and yes, it's one of the few legitimate homes for `!important` (chapter 5: the nuclear option, justified when accessibility must beat any specificity). Paste it at the end of your stylesheet today and never ship a site without it. The deal is simple: you get to play with motion *because* the users it harms can turn it off. (Test it: DevTools → Rendering → "Emulate CSS prefers-reduced-motion".)

---

## The three principles — motion that means something

> **You now have the tools to animate everything. What separates a polished site from a carnival?**

Three principles, and they're the actual content of this leaf — the properties were just the vehicle:

1. **Fast.** UI motion lives at **150–300ms** (micro-feedback like the button press: ~100ms). Under ~100ms reads as instant; past ~400ms the user is *waiting for your interface to finish performing*. When in doubt, shorter.
2. **Purposeful.** Every animation answers one of two questions: *did that work?* (feedback — hover, press, form response) or *where did that come from?* (orientation — panels entering, content appearing). Motion answering neither question is decoration, and decoration that moves is distraction.
3. **Consistent.** Same durations, same easings, same distances across the whole site — tokenize them (`--transition-fast: 150ms ease-out`) like every other design decision since leaf 2. Because meaning comes from contrast: **if everything moves, nothing means anything.** One deliberate lift on a card carries information; forty animated entrances carry a headache.

---

## The mental model to keep

> **Motion is physical feedback, spent from a budget.** Transitions ride state changes — declared on the base rule so both directions ease; keyframes run free of any trigger. You animate the two cheap properties (`transform`, `opacity`) with the right curve (`ease-out` to arrive, `ease-in-out` to travel), fast (150–300ms), only where it answers *did that work?* or *what just happened?* — and `prefers-reduced-motion` can switch the whole show off, because for some users the show hurts.

---

## Exercises — show me

All in `~/web/`, on top of leaf 3's surfaces.

1. **(Q1)** Add transitions to your buttons and links (color/background, ~200ms, `ease-out`). Then deliberately move the `transition` line onto `:hover`, show me the exit snap, explain *why* the way back broke, and fix it.
2. **(Q2)** On a scratch page, animate a box's `width` and a twin's `transform: scale()` side by side. Tell me which properties re-run layout and which don't — and recite the two-property rule.
3. **(Q3)** One element, same movement, three copies: `linear`, `ease-out`, `ease-in-out`. Show me all three and tell me where you'd use each.
4. **(Q4)** Build the hover-lift on your real cards — `translateY` plus a shadow step up your elevation scale, both transitioned — and the press effect on your buttons via `:active`. Show me why the lift needs *both* the movement and the shadow change (disable one, feel the glitch).
5. **(Q5)** Build the spinner (pure CSS, `@keyframes`, `linear infinite`) and add the one-time fade-in to your hero. Read your `animation` shorthand back to me slot by slot.
6. **(Q6)** Add the `prefers-reduced-motion` block, emulate the preference in DevTools, and show me your site holding still. Tell me in one sentence why this ships on every project, and why its `!important` is justified.
7. **(Q7)** Audit pass, live: walk me through every animation on your site and justify each against the three principles — feedback or orientation, 150–300ms, consistent tokens. Anything you can't justify, delete while I watch. (Deleting is passing.)
