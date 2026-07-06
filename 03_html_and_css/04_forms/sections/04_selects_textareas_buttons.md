# Selects, textareas & buttons — the rest of the toolbox

*Part of Layer 3 — The Web's Materials · Chapter 4: Forms · reading time ~25–35 min · build every example in real files.*

`<input>` covers a lot of ground, but three jobs outgrow it: choosing from a *long* list (a country picker with two hundred radio buttons is a war crime), writing more than one line of text, and — the humble thing you've been using all chapter without examining it — the button. The button, it turns out, hides one of the most classic bugs in web development, one you will meet in real code and should meet *here* first, on purpose.

---

## Questions you'll be able to answer

1. How does `<select>` work, and what's the difference between an option's `value` and its display text?
2. When do you pick a `<select>` over radio buttons — and vice versa?
3. What is `<datalist>`, and how is "suggesting" different from "restricting"?
4. Why does `<textarea>` have a closing tag and content, when `<input>` has a `value` attribute?
5. What are the three `type`s of `<button>`, which one is the **default** inside a form, and what classic bug does that default cause?
6. What does `disabled` do — and what happens to a disabled control's data on submit?
7. Why is a real `<button>` always better than a clickable `<div>`?

---

## `<select>`: one value from a long list

> **Your signup form needs a country. Two hundred countries. Two hundred radio buttons?**

That's the pain `<select>` removes — a compact drop-down holding any number of `<option>`s:

```html
<label for="country">Country</label>
<select id="country" name="country">
  <option value="">— choose —</option>
  <option value="ar">Argentina</option>
  <option value="uy">Uruguay</option>
  <option value="us">United States</option>
</select>
```

Note where the pair's two halves live: **`name` sits on the `<select>`**, and the **chosen option supplies the value**. And each option has *two* faces — the `value` attribute (what the *server* receives: `ar`) and the text content (what the *human* reads: `Argentina`). Machine-facing and human-facing, cleanly separated; the query string after submitting is `country=ar`, and no backend ever has to parse a display string. If you omit `value`, the text itself is submitted — fine for quick cases, but real systems almost always want stable codes on the wire and translatable text on the screen. (Familiar shape, by the way: radio buttons split the same way — `value` for the wire, label for the human.)

Preselect with the `selected` attribute on an option (the drop-down cousin of `checked`). And when a list gets long enough to need headings — think a timezone picker split by continent — `<optgroup label="South America">` wraps a run of options under a non-selectable caption.

> **So: radios or a select? Both produce "one value from N options."**

Rule of thumb: **few options (roughly 5 or fewer) → radios; many → select.** The trade is visibility versus space. Radios show *every* choice at once — nothing hidden, one click, easy to compare — but each option costs screen space. A select is compact at any size but hides the choices behind a click and can't be compared at a glance. Your three-option `plan` group is right as radios; a country list is only sane as a select.

---

## `<datalist>`: suggestions, not restrictions

One short but sharp distinction. A `<select>` **restricts**: the user picks from your list, full stop. Sometimes you want the opposite — a free text field that *offers* completions but accepts anything. That's `<datalist>`, attached to a normal input by id:

```html
<label for="role">Role</label>
<input id="role" name="role" list="roles">
<datalist id="roles">
  <option value="Developer"></option>
  <option value="Designer"></option>
  <option value="Product Manager"></option>
</datalist>
```

Typing shows matching suggestions; typing something else entirely is *also fine* and submits as-is. Keep the pair straight — **select = closed list, datalist = open list with hints** — and the corollary: a datalist gives you zero guarantees about what arrives at the server. Brief tool, worth knowing exists.

---

## `<textarea>`: room to write

> **A bio, a support message, a cover letter — where does multi-line text go?**

Not in an `<input>` (strictly one line). The multi-line control is `<textarea>` — and notice something structurally different about it:

```html
<label for="bio">Bio</label>
<textarea id="bio" name="bio" rows="5" cols="40">I am the default text.</textarea>
```

It has a **closing tag**, and its default value is its **content** — between the tags — not a `value` attribute. Why the inconsistency? Because its value is *document-like*: multiple lines, line breaks preserved, potentially long. Attributes are a cramped place for a paragraph; content is where HTML puts text with room to breathe. (Practical corollary: whitespace between the tags is real — even a stray newline from pretty indentation becomes part of the default value. Keep `<textarea></textarea>` snug when you want it empty.)

`rows` and `cols` give a rough starting size in lines and characters — a structural hint, not layout; real sizing comes with CSS. Browsers typically add a drag-to-resize handle for free. On submit it's still just a pair — `bio=...` with the line breaks URL-encoded — the envelope doesn't care how big the letter is.

---

## `<button>` — and the type trap

You've been writing `<button>Submit</button>` all chapter and it "just worked." Time to find out why — the hard way.

> **You add a second button to your form — "Cancel", linking-back behavior to be wired up someday. You click it. The form *submits*. What just happened?**

You hit the trap. `<button>` has a `type` attribute with three values — and inside a form, **the default is `type="submit"`**:

- **`type="submit"`** — submits the enclosing form. *The default*, even for a button whose text says Cancel, Back, Show password, or Add another row.
- **`type="button"`** — does **nothing** on its own; it exists as a handle for behavior to be attached later. (JavaScript — next layer, one line, moving on.)
- **`type="reset"`** — wipes the form back to its default values. Rarely what anyone wants; users hit it by accident and lose their work. Know it, avoid it.

This is a genuinely classic production bug — "why does clicking *anything* in my form submit it?" — and the discipline that prevents it is simple: **inside a form, always write `type` explicitly on every button.** `type="submit"` for the one that submits; `type="button"` for everything else. Never rely on the surprising default.

While we're here: you'll also meet `<input type="submit" value="Sign up">` in older code — an input wearing the submit costume. It works, but `<button>` won — it takes real content between its tags (text, an icon `<img>`, any markup), while an input can only render its flat `value` string. Write `<button type="submit">` and read the old form when you meet it.

---

## `disabled`: switched off, and off the wire

Any control — inputs, selects, textareas, buttons — accepts the boolean `disabled` attribute: grayed out, unfocusable, unclickable. Two things to know beyond the obvious:

```html
<button type="submit" disabled>Sign up</button>
```

First, the wire rule: **a disabled control submits nothing** — like an unchecked checkbox, its key is simply absent from the envelope. Disable a filled-in field and its data silently stays home; that one surprises people. Second, a caution: a disabled control is also invisible to keyboard focus, so "disable submit until the form is valid" — a pattern you'll meet later — has accessibility trade-offs, since users can't even land on the button to be told *why* it's off. For now: know what `disabled` does, use it sparingly.

---

## A real button vs a clickable `<div>`

> **Later, CSS will let you make *anything* look like a button. So why insist on `<button>`?**

Chapter 3 already gave you the answer in general form; here is its most important special case. Style a `<div>` to look like a button, and it looks the part while *being* nothing: not focusable with `Tab`, not activated by `Enter` or `Space`, announced to a screen reader as nothing at all, and — inside a form — not a submitter. A real `<button>` carries all of that natively, plus the submit machinery, for free. Rebuilding it on a `<div>` means reimplementing focus, keyboard handling, and announcements by hand (in JavaScript, badly, later).

The element name is the behavior. Buttons are the sharpest instance of the chapter-3 law: **pick the element that *is* the thing, not one that can be dressed up as the thing.**

---

## The mental model to keep

> **Everything in the toolbox is still just a `name=value` pair generator with a different mouth: `select` picks one value from a closed list (stable `value` for the wire, readable text for the human), `datalist` merely *suggests*, `textarea` holds document-like text as content rather than in an attribute — and a `button` inside a form submits it unless you explicitly say otherwise.** Say otherwise: every button gets an explicit `type`. And a control that's `disabled` isn't just gray — it's off the wire entirely.

---

## Exercises — show me

Final growth spurt for `signup.html` in `~/web/` — after this it's a complete form.

1. **(Q1)** Add a country `<select>` (a placeholder option plus 5–6 countries, short codes as `value`s, full names as text). Submit and show me the query string: point at which face of the option traveled and which stayed on screen.
2. **(Q1)** Split the countries into two `<optgroup>`s (e.g. *South America* / *North America*) and mark one option `selected` as the default. Show me both working.
3. **(Q2)** Your form now has both a radio group (`plan`, 3 options) and a select (`country`, many). Tell me why each got the control it did, and the rule of thumb.
4. **(Q3)** Add the `role` input with a `<datalist>` of 3–4 suggestions. Show me: pick a suggestion and submit; then type something *not* in the list and submit that too. State the select-vs-datalist distinction in one sentence.
5. **(Q4)** Add a `bio` textarea (`rows`/`cols` set) with a default value as content. Write three lines in it, submit, and find your line breaks in the encoded query string. Then explain why textarea's default lives between the tags instead of in a `value` attribute.
6. **(Q5)** Reproduce the classic bug live: add a second button labeled `Cancel` with **no** `type`, click it, and show me the form submitting. Fix it with `type="button"`, show the fix, and state the house rule about buttons in forms.
7. **(Q6)** Add `disabled` to a *filled-in* input, submit, and show me its key missing from the query string. Remove it again.
8. **(Q7)** Tab through the whole finished form with the keyboard: reach every control and both buttons, activate submit with `Enter`. Then tell me three concrete things a styled `<div>` posing as your submit button would fail to do.
