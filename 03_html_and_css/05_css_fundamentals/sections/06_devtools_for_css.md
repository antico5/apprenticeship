# DevTools for CSS — the workflow that replaces guessing

*Part of Layer 3 — The Web's Materials · Chapter 5: CSS Fundamentals · reading time ~25–35 min · DevTools open on your own site the whole way through.*

Count what one styling decision costs you right now. "Is 24px enough space here, or 32?" — switch to the editor, change the value, save, switch to the browser, F5, squint. Not quite. Switch back, change, save, switch, F5. Five values, six round trips, and by the third you can't remember what the first one looked like. The edit → save → F5 loop from section 1 is honest, but for *tuning* — the try-ten-values-pick-one work that styling mostly is — it's molasses.

Meanwhile there's a hover style you can't debug at all: the moment you move the cursor into DevTools to inspect the element, it isn't hovered anymore. The style you're hunting evaporates on approach.

You've already used DevTools as a *reading* instrument — the DOM in chapter 1, the cascade's verdicts in [section 4](./04_cascade_specificity_inheritance.md). This section makes it a *writing* instrument: a live CSS laboratory wired directly into the page. This is the leaf that sets how you'll actually work, every day, from now on.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you change a CSS value live on the page — and nudge it with the keyboard until it looks right?
2. How do you switch a declaration off, or try a brand-new rule, without touching your files?
3. What happens to all these live edits on reload — and what habit does that force?
4. When Styles shows a wall of rules, how does the Computed tab give you the final answer — and trace it back to the rule responsible?
5. How do you inspect and edit a `:hover` or `:focus` style when interacting with DevTools breaks the state?
6. On a site you didn't write, how do you find which rule to change?
7. What's the four-step debugging protocol for every "CSS isn't doing what I want" moment?

---

## The Styles panel as an editor

> **Ten round trips to tune one padding value. What if the browser let you turn the knob and watch?**

It does. Inspect an element on your site and look at the Styles panel — every value in it is **editable, live**:

- **Click any value** and it becomes an input box. Type a new one; the page updates *as you type*. No save, no F5.
- **Arrow keys are the knob.** With a numeric value selected, ↑/↓ nudge by 1; Shift+↑/↓ jump by 10; Alt+↑/↓ creep by 0.1. This is the move that changes how styling feels: select the padding, hold ↑, and *watch the box grow* until your eye says stop. You're not guessing numbers and checking — you're steering by sight and reading off the number your eye chose.
- **Every declaration has a checkbox** (hover the rule to see them). Untick to switch that declaration off; tick it back. "What is this rule even doing?" is now answered by toggling it and watching — the single fastest way to attribute any visual effect to its cause.
- **Add what isn't there.** Click in the empty space of any rule to add a declaration to it; use the `+` button to create a whole **new rule** — DevTools drafts a selector for the inspected element and you write declarations into it, trying ideas that don't exist in any file yet.
- **The color picker.** Every color value shows a little swatch — click it. A full picker opens: drag to explore, pull the hue and alpha sliders, and — remember [section 5](./05_colors_and_units.md) — click the small format toggle to cycle the same color through hex / `rgb()` / `hsl()`. There's also an eyedropper: pick any color straight off the page. Tuning a hover shade means dragging the lightness down while watching the real link, live.

While you're here, meet one more panel fixture: the **box model diagram** — the colored nested rectangles at the bottom of the Styles panel (blue core, green/orange/tan rings). It's a live map of the element's *spatial* anatomy, every layer editable by double-click, and it answers questions you don't have the vocabulary for yet. Next chapter is entirely about it; for today, just notice that hovering its layers highlights them on the page.

### The catch that keeps you honest

> **You've spent ten minutes live-tuning the page until it's perfect. Then you hit F5. What happens?**

**Everything vanishes.** Every live edit was made to the browser's *in-memory* copy of the page — never to `~/web/css/styles.css`. Reload re-reads your files, and your files never changed. Ten minutes of tuning, gone — this *will* happen to you once, and once is usually enough.

So the discipline, stated as a law: **DevTools is the laboratory; the file is the truth. Experiment live, then immediately copy every keeper back to the stylesheet.** Right-click a rule in the Styles panel to copy it, or just retype the final values — either way, the transfer is a deliberate step in the workflow, not an afterthought. Tune → copy back → save → F5 → confirm the page still looks like your experiment. That last confirmation matters: it proves the truth on disk now matches the experiment in memory.

---

## Computed: the verdict, not the argument

> **Styles shows every rule that *touched* the element — on a real page, that's a wall. You just want to know: what font size did this element actually end up with, and who's responsible?**

That's the **Computed** tab, and you met it in section 4: after the cascade has fought all its fights and inheritance has filled the gaps, Computed lists the **final value of every property** — one line each, no arguments, just verdicts. The workflow:

- **Filter box at the top**: type `font` and everything irrelevant disappears. This is how you use it — you never scroll Computed, you filter it.
- **Expand a property** (the little arrow): every rule that competed for it, winner on top, with a link to its file and line. This is the reverse index: Styles answers "what does this rule do?", Computed answers **"who did this to my element?"** — and one click lands you on the exact line in the exact file.

Styles when you're *writing*; Computed when you're *tracing*. Two directions through the same cascade.

---

## Forcing state: the hover you can finally hold

> **The nav link's hover color is wrong. You move the cursor to DevTools to inspect it — and the hover is gone. How do you debug a state you can't hold?**

You *force* it. In the Styles panel, find the **`:hov`** button (top of the panel). It opens checkboxes for `:hover`, `:focus`, `:active`, `:visited`, and friends. Tick `:hover`, and the browser now treats the selected element as hovered — *permanently, cursor be damned*. The hover styles apply and **stay applied** while you inspect them, arrow-key them, recolor them with the picker.

This unlocks debugging every state style you wrote in [section 3](./03_combinators_pseudo_classes_elements.md): force `:focus` and tune your focus ring without holding Tab; force `:visited`, `:active`, or force `:hover` *and* `:focus` together to check they compose. (You can also right-click the element in the Elements tree → *Force state* — same feature, second door.) Before this button, the state you were styling and the tool you were styling it with fought over the mouse; now they don't.

---

## Reading sites you didn't write

> **Some site's nav does exactly the underline effect you want. On a page with thousands of rules and none of your class names — where do you even start?**

Same instrument, bigger specimen — and this is a genuinely professional skill, because at the studio you'll spend far more time in stylesheets you didn't write than ones you did. The protocol:

1. **Inspect the exact element** (right-click the thing itself, then check you're on the right node in the tree — chapter 1 skill).
2. **Styles panel, top of the list** — the winning rules. Minified class names (`.x7f2a`)? Doesn't matter: the *declarations* are readable, and declarations are what you came for.
3. **Suspect a state?** Force `:hover` and watch which rule lights up in the panel.
4. **Not sure which declaration makes the magic?** Toggle declarations off one at a time until the effect dies — whatever you just unticked is the answer.
5. **Want it?** Copy the declarations into your own stylesheet, under your own meaning-named class.

Every site you can see, you can read. That's not piracy — it's how CSS has always been learned; the view-source-ness of the web is a feature. What you take is the *technique*, rebuilt under your own names.

---

## The protocol

Wrap the whole chapter into one habit. Every CSS problem — wrong look, missing style, mystery gap — runs the same four steps:

1. **Reproduce** — get the wrong thing on screen, reliably. (A bug you can't summon is a bug you can't fix.)
2. **Inspect** — right-click it. Styles: is your rule there? Crossed out? Absent? (Section 4's fork: absent means selector/loading problem; crossed out means cascade fight — you know how to score those now.) Computed when you need "who did this?"
3. **Experiment live** — toggle, nudge, recolor, force states, try new rules *in the browser* until it looks right. Cheap, instant, consequence-free.
4. **Commit to the file** — copy the fix into `styles.css`, save, F5, confirm it survived.

Recognize the shape? It's Layer 1's *inspect first, then ask* wearing CSS clothes. There, the discipline was: read the error, check the file, run the probe — *then* bring a sharp question. Here it's: reproduce, inspect the cascade, experiment — and if you do get stuck, you arrive not with "my CSS doesn't work" but with *"the rule matches but loses to this inline style, and I don't understand where that inline style comes from"* — a question that's already 80% of the answer. The tool changed; the engineer didn't.

---

## The mental model to keep

> **The browser isn't just where CSS runs — it's where CSS is *worked on*. DevTools is a live laboratory: Styles edits the argument, Computed reads the verdict, `:hov` freezes the states, and toggling declarations ties effects to their causes. But the lab bench is wiped on every reload — so the loop is always reproduce → inspect → experiment live → commit to the file. The file is the truth; the browser is where you find out what the truth should be.**

This closes the fundamentals: you can attach CSS, select anything, predict every conflict, spell any value, and debug it all live. Next chapter, the other half of what CSS *is* begins — every element is a box, and layout is the art of arranging boxes.

---

## Exercises — show me

All on your own `~/web/` site except the last one. "Show me" here means: do it live in front of me, or narrate a screen recording — this leaf is about *workflow*, and workflow only shows in motion.

1. **(Q1)** Live-tune your site's header: select its padding value in the Styles panel and adjust with ↑/↓ and Shift+↑/↓ until it looks right — no editor, no F5. Tell me the value your eye chose.
2. **(Q2)** Pick a styled element and, by toggling declarations off one at a time, tell me which single declaration contributes most to its look. Then add a brand-new rule with the `+` button — something not in your stylesheet — and show it applying.
3. **(Q3)** The hard-way lesson, on purpose: make three visible live edits, hit F5, and watch them vanish. Then redo one properly — experiment, copy back to `styles.css`, save, reload — and show me it *survives* the reload. State the law in your own words.
4. **(Q4)** Pick a paragraph deep in your page. Using only the Computed tab (filter, expand), tell me its final `font-size` and `color`, and for each, the exact file and line of the winning rule — including whether the value was set or inherited.
5. **(Q5)** Force `:hover` on a nav link and, while it's frozen, retune the hover color with the color picker — cycling the value through hex, `rgb()`, and `hsl()` while you're in there. Commit the keeper to the file. Then force `:focus` on a form input and show me your focus style holding still.
6. **(Q6)** Field trip: on a real site you admire, find one effect you like, identify the exact declarations that create it (toggle to prove it), and rebuild it in your own stylesheet under a meaning-named class. Show me both — theirs in their DevTools, yours in your file.
7. **(Q7)** I'll break one rule in your stylesheet while you're not looking (or have a peer do it). Run the four-step protocol out loud — reproduce, inspect, experiment, commit — and fix it. The narration is the deliverable: I want to hear the fork at step 2 (absent vs crossed out) spoken as you hit it.
