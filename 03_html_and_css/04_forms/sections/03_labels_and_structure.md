# Labels & structure — every control gets a name tag

*Part of Layer 3 — The Web's Materials · Chapter 4: Forms · reading time ~25–35 min · build every example in real files.*

Open your `gallery.html` from the last section and look at it with fresh eyes: a column of naked boxes. *You* know which one is the email and which is the nickname — you wrote them five minutes ago. Nobody else does. A form whose fields don't announce themselves isn't a form; it's a quiz. This section is about wiring every control to a visible, machine-readable name — and it's a direct continuation of the accessibility work from chapter 3, because the same wiring that helps a mouse user helps a screen-reader user, for the same structural reason.

---

## Questions you'll be able to answer

1. How do you attach a caption to a control so that browsers — and assistive tech — know they belong together?
2. What are the *two* concrete things a properly wired `<label>` buys you?
3. Why is `placeholder` **not** a substitute for a label?
4. How do you group related controls — radio groups especially — so the *group itself* has a name?
5. What does the `autocomplete` attribute do, and why fill it in?
6. How do you mark required fields, and how do you structure a whole form document so it reads well *before any CSS exists*?

---

## The wire: `label`, `for`, and `id`

> **You can write "Email" next to a box. How does the browser know the text and the box are one unit — rather than two strangers who happen to be adjacent?**

Proximity means nothing to a machine; you learned that lesson in chapter 3. The explicit wire is the `<label>` element, connected by matching its `for` attribute to the control's `id`:

```html
<label for="email">Email</label>
<input type="email" id="email" name="email">
```

Read the plumbing carefully, because two different attributes are doing two different jobs and beginners constantly conflate them:

- **`id`** is the element's address *within the page* (the same `id` you met with fragment links in chapter 2). `for` points at it. Page-side plumbing.
- **`name`** is the submission key from section 1. Server-side plumbing. The browser never uses `name` to connect labels.

They often hold the same word (`id="email" name="email"`) — that's convention and convenience, not a requirement, and the redundancy is why it's easy to mix them up. One faces the page; the other faces the wire.

There's a second form of the wire — wrap the control inside the label, and no `for`/`id` is needed:

```html
<label>Email <input type="email" name="email"></label>
```

Both are correct. The explicit `for`/`id` version is the more common house style in real codebases (it survives layout rearrangement better); the wrapping version is handy for compact things like a checkbox and its text.

> **Fine — but what does the wire actually *buy*?**

Two concrete things, one for every user and one that's pure chapter-3 material:

1. **A bigger click target.** Click the *text* of a wired label and the control activates — focus lands in the text box, the checkbox toggles. Try hitting a bare 13-pixel checkbox on a phone, then try clicking its whole label instead. This alone is reason enough.
2. **A name for assistive tech.** A screen reader landing on a wired input announces *"Email, edit text."* On an unwired one it announces *"edit text"* — a box with no clue what belongs in it. This is the exact `alt`-text lesson from chapter 3 wearing a form costume: the visual association in your head must be made **structural** or it doesn't exist for everyone.

House rule from here to the end of your career: **every control gets a wired label.** No exceptions in this training; vanishingly few in real work.

---

## The placeholder crime

> **Plenty of real sites show gray hint text *inside* the box and no label at all. They shipped it — so it must be fine, right?**

It's not fine; it's the single most common form-accessibility failure on the web. The `placeholder` attribute puts hint text inside an empty control:

```html
<input type="email" id="email" name="email" placeholder="ada@example.com">
```

As a *supplement* — showing an example of the expected format — it's perfectly good. As a *replacement for the label*, it fails on a mechanism you can verify in ten seconds: **the moment the user types one character, the placeholder vanishes.** Now run the scenario: the user fills six fields, gets distracted, comes back — six boxes with text in them and *no field says what it is*. Was that box the shipping address or the billing address? To check, they'd have to delete their own answer to make the hint come back. Add that placeholder contrast is typically too low, and that screen-reader support for placeholder-as-name is unreliable, and the verdict is simple:

**A placeholder is a hint about the answer. A label is the name of the question. The question may never disappear.**

---

## Naming the group: `fieldset` and `legend`

> **Your radio buttons each have a label now — `Free`, `Pro`, `Enterprise`. But what tells the user those three answer the question "which plan?"**

Labels name *controls*; nothing so far names a *group of controls*. That's the job of `<fieldset>` (the grouping box) and `<legend>` (the group's caption, written as its first child):

```html
<fieldset>
  <legend>Plan</legend>
  <label><input type="radio" name="plan" value="free" checked> Free</label>
  <label><input type="radio" name="plan" value="pro"> Pro</label>
  <label><input type="radio" name="plan" value="enterprise"> Enterprise</label>
</fieldset>
```

The browser draws a modest border (restyle it later — chapter 5 onward), and — the real point — a screen reader announces the legend *along with* each option: *"Plan, Free, radio button, 1 of 3."* Without the fieldset, a user tabbing straight into the group hears "Free, radio button" and has no idea what question they're answering. Radio and checkbox groups are the canonical case; larger forms also use fieldsets for sections like "Shipping address" vs "Billing address" — same idea, structure that announces itself, straight out of chapter 3.

---

## `autocomplete`: help the browser help the user

One paragraph, because it's one attribute — but a professional-grade one. Browsers can fill known fields (name, email, address, country) from the user's saved data, but they're guessing which field is which from your markup. The `autocomplete` attribute removes the guesswork with standard tokens: `autocomplete="email"`, `"name"`, `"street-address"`, `"country"`, and a long standardized list you look up when needed. One attribute per field, and returning users fill your signup form in two keystrokes instead of forty. Given what you know about how much free machinery the browser carries, this should feel like a familiar trade: a word from you, a feature from the platform. Sprinkle it on any field a browser could plausibly know.

---

## Marking required fields — the convention

You'll wire actual `required` *enforcement* in the last section of this chapter; here we settle how to *communicate* it, because that part is labeling. The convention you'll see everywhere: required fields carry a marker in the label — typically an asterisk — with a note near the top of the form explaining it (*"Fields marked * are required"*):

```html
<label for="email">Email *</label>
```

Two refinements worth adopting: if *most* fields are required, flip the convention and mark the optional ones instead (`Nickname (optional)`) — fewer markers, less noise; and never rely on color alone to signal requiredness (chapter 3 again: some users don't perceive your red).

---

## Structuring the whole document

> **No CSS exists yet in your world. Can a form still be *readable*?**

Completely — and if it isn't readable bare, CSS will only decorate the confusion. A form is a document like any other, and everything from chapters 2–3 applies:

- **A heading** (`<h1>`/`<h2>`) saying what the form is for, and a sentence of context if needed.
- **One field per line** — label, then control. `<p>` per field is a time-honored, perfectly semantic wrapping; `<div>` is common too. Vertical stacking is what users scan fastest anyway.
- **Fieldsets** for the groups, as above.
- **Source order = tab order.** Press `Tab` and focus walks your form in document order. Keyboard-only users (chapter 3) live by this — keep the order the same one a sighted user would read.
- **The submit button last**, after everything it submits.

Columns, alignment, spacing — all of that arrives with the CSS chapters, and your unstyled-but-structured form will take styling gracefully *because* the bones are right. Structure first, always.

---

## The mental model to keep

> **A form is a conversation, and structure is what keeps it honest: every control wears a permanent name tag (`label`, wired by `for`/`id`), every group of controls wears one too (`fieldset`/`legend`), and hints (`placeholder`) never impersonate names.** The wiring pays double — bigger click targets for everyone, announced names for assistive tech — and a form that reads cleanly with zero CSS is a form whose structure is actually right.

---

## Exercises — show me

Keep growing `signup.html` in `~/web/`. By the end of this section it should look like a real (unstyled) signup form.

1. **(Q1, Q2)** Wire a `<label>` with `for`/`id` to every control in `signup.html`. Then show me both payoffs live: click a label's *text* and show focus landing in its input; click the `newsletter` checkbox's label text and show it toggling.
2. **(Q1)** Rewire the newsletter checkbox using the *wrapping* label form instead. Show me both styles in your file and tell me the plumbing difference (what connects each).
3. **(Q1)** In one sentence each, tell me what `id` is for and what `name` is for on the same input — and which of the two the label wire uses.
4. **(Q3)** Add a `placeholder` with an example email to the email field — alongside its label. Then, in `gallery.html`, make one field with *only* a placeholder and no label; type into it, and show me the crime: the field's name is gone. Tell me the one-line rule.
5. **(Q4)** Wrap the `plan` radio group in a `<fieldset>` with a `<legend>`. Show me the result in the browser, and tell me who benefits from the legend besides sighted users, and how (chapter 3 vocabulary welcome).
6. **(Q5)** Add sensible `autocomplete` tokens to the email (and any name/address) fields. Tell me in one sentence what the browser does with them.
7. **(Q6)** Mark the required fields per the convention, put the explaining note at the top, and show me the full form: heading, one field per line, fieldset, submit button last. Then put your mouse away and fill the entire form with `Tab` and the keyboard only — show me the focus order matching the reading order.
