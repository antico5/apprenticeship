# The input catalog — one element, many personalities

*Part of Layer 3 — The Web's Materials · Chapter 4: Forms · reading time ~30–40 min · build every example in real files.*

You have the envelope. Now you need the things that go *inside* it — the boxes, toggles, pickers, and sliders the user actually touches. HTML's answer is strange at first sight: it's mostly **one single element**, `<input>`, wearing a couple of dozen different costumes. Which costume it wears is decided by one attribute — and choosing the right one is one of the cheapest professional wins in all of frontend work: you type one word, and the browser hands you a date picker, a mobile email keyboard, or a file dialog that took someone else years to build.

---

## Questions you'll be able to answer

1. Why is `<input>` one element with a `type` attribute, rather than thirty different elements — and what happens if the browser doesn't recognize your `type`?
2. What do the main `type` values do, and what do you get **for free** by picking the right one?
3. What's the difference between a **checkbox** and a **radio button** — and what makes several radios act as one group?
4. What determines the `value` that gets submitted for each kind of input, and how do you preset defaults?
5. What is a `hidden` input for, if the user can't see it?
6. How do you verify what any given control *actually submits*?

---

## One element, many personalities

> **A text box, a password box, a checkbox, a slider, and a file picker are wildly different things. Why are they all the same tag?**

Because to the *form*, they're all the same thing: a source of one `name=value` pair. The differences are in how the **user** interacts with them, and that's what `type` selects:

```html
<input type="text"     name="nickname">
<input type="password" name="pass">
<input type="checkbox" name="newsletter">
```

Note that `<input>` is a **void element** — like `<img>` from chapter 2, it has no closing tag and no content. Everything about it lives in its attributes.

There's a beautiful safety property hiding here, and it explains the design: **an unknown `type` falls back to `type="text"`.** When newer types were added over the years, old browsers didn't crash on them — they just showed a plain text box, and the form kept working. Same graceful-degradation spirit you saw throughout HTML: the page bends, it doesn't break. It also means the *worst case* of picking a fancy type is a working text box — so there is never a reason not to pick the most specific type you can.

---

## The catalog

> **What's on the menu?**

Don't memorize this table — build it (that's this section's exercise, a "type gallery" page). Skim now, return often.

| `type` | What the user sees / does | What you get free |
|---|---|---|
| `text` | one-line text box | the default; the baseline |
| `email` | text box for an email | email-shaped validation on submit; `@`-key mobile keyboard; better autofill |
| `password` | text box that masks characters | masking, "don't show this on screen" behavior |
| `number` | box for a number | spinner arrows; numeric mobile keyboard; only-a-number validation |
| `tel` | box for a phone number | phone-pad mobile keyboard (no validation — phone formats are chaos) |
| `url` | box for a URL | URL-shaped validation; URL mobile keyboard |
| `search` | text box for searching | a clear-✕ button in some browsers; semantics |
| `date`, `time`, `datetime-local`, `month`, `week` | calendar / clock pickers | an entire localized date-picker UI, and values in one standard format (`2026-07-05`) |
| `color` | a color swatch | a full color-picker dialog |
| `range` | a slider | drag-a-slider UI for "roughly this much" values |
| `file` | a "Browse…" button | the OS file dialog |
| `hidden` | **nothing** | a pair that submits without any UI (below) |
| `checkbox` | an on/off toggle | independent yes/no choices (below) |
| `radio` | one-of-several dots | grouped single choice (below) |

Two footnotes before the interesting cases:

- **`file` is the one that won't fully work yet.** Selecting a file is fine, but actually *transmitting* one requires `method="post"` **plus** `enctype="multipart/form-data"` — the encoding trap covered at the end of the [form-element leaf](./01_the_form_element.md), where you already watched the difference in the Network panel. *Receiving* the file takes a backend, so end-to-end uploads return in the backend layer — but the request side you can already read.
- **Why the right type is free money.** Every column-three entry is work you didn't do: on a phone, `type="email"` summons a keyboard with `@` front and center; `type="date"` replaces the misery of "MM/DD/YYYY? DD/MM?" with a picker *and* a standard wire format; `type="email"` rejects `not-an-email` before it ever leaves the browser. One attribute. This is what "the platform gives it to you" means, and you should develop a reflex of suspicion whenever you see `type="text"` holding something that clearly isn't free-form text.

---

## `value`: what actually travels

> **The pair is `name=value`. Where does the value come from?**

It depends on the personality, and this is worth being precise about:

- **Text-like inputs** (`text`, `email`, `password`, `number`, …): the value is **whatever the user typed**. You can prefill it with a `value` attribute — `<input name="city" value="Rosario">` starts filled in, and the user may edit it. (Prefilling is how "edit your profile" forms arrive with your current data already in the boxes.)
- **Pickers** (`date`, `color`, `range`): the value is the machine-readable form of what they picked — `2026-07-05`, `#ff8800`, `42`. Sliders and ranges use `min`/`max` to bound their travel.
- **Checkboxes and radios**: the `value` attribute is **fixed by you**, and the user's action decides only *whether* it's sent (checkbox) or *which one* is sent (radio). More below.
- **`hidden`**: the value is whatever you wrote, full stop.

---

## Checkbox vs radio — the `name`-group insight

> **Both are little clickable toggles. Why two types, and what makes radios "know about each other"?**

They answer two different questions:

- A **checkbox** answers *"yes or no?"* — each one **independent**. Newsletter? Terms accepted? Extra cheese? Any combination may be checked.
- A **radio** answers *"which one?"* — a **group** where choosing one deselects the others. Plan: free / pro / enterprise. Exactly one.

Now the part that trips everyone up once, so let's trip on it deliberately. What makes three radio buttons act as one group? Not nesting. Not proximity on the page. **A shared `name`:**

```html
<input type="radio" name="plan" value="free">
<input type="radio" name="plan" value="pro">
<input type="radio" name="plan" value="enterprise">
```

All three claim the same key, `plan` — and since one key can carry one value, the browser enforces it in the UI: picking one releases the others. The submitted result is a single pair, `plan=pro`, whose value came from the chosen button's `value` attribute. The grouping mechanism *is* the submission mechanism. (Corollary: if your radios don't deselect each other, you mistyped one of the `name`s. Now you know exactly what to check.)

Checkboxes have their own quirk worth knowing cold: an **unchecked checkbox submits nothing at all**. Not `newsletter=false` — *nothing*; the key is simply absent, and servers must treat absence as "no." Checked, it submits its `value` (or the string `on` if you didn't set one — set one). And since checkboxes are independent, several *may* share a name to mean "pick any of these": `toppings=cheese&toppings=olives` — one key, twice. Legal, and every backend framework has a way to receive it as a list.

Defaults: preset a checkbox or radio with the `checked` attribute (a boolean attribute — present or absent, like you saw with others in chapter 2):

```html
<input type="radio" name="plan" value="free" checked>
```

---

## `hidden`: the pair with no face

> **What use is an input the user can't see or touch?**

Sometimes *the page* knows something the submission needs, but the user shouldn't have to (or be able to) type it: which article this comment belongs to, which step of a flow you're on. A hidden input rides along in the envelope with no UI at all:

```html
<input type="hidden" name="article_id" value="8412">
```

One honest caveat, planted early because it blooms in the security discussion at the end of this chapter: **hidden ≠ secret.** It's right there in View Source and DevTools, and anyone can change it before submitting. Hidden is about *not bothering the user*, never about trust.

---

## The mental model to keep

> **Every control is a machine for producing one `name=value` pair, and `type` chooses the machine.** Text-likes let the user write the value; pickers produce one in a standard format; radios share a `name` to fight over a single key; checkboxes each own a yes/no key that goes silent when unchecked; `hidden` is a pair with no UI. Pick the most specific `type` that fits and the browser pays you in keyboards, pickers, and validation you didn't build.

When in doubt about *any* control, there is one ground truth: submit it through a GET form and **read the query string**. That's the wire; everything else is decoration.

---

## Exercises — show me

Still in `~/web/`, still with the local server. Everything submits via `method="get"` so the URL bar is your x-ray.

1. **(Q2, Q6)** Build `gallery.html`: one GET form (action can be `welcome.html`) containing one input of **each** type from the table above except `file` — each with a sensible `name`. Fill them in, submit, and walk me through the resulting query string, matching every pair back to its control.
2. **(Q2)** In the gallery, show me three things you got for free: the date picker on `type="date"`, the color dialog on `type="color"`, and what `type="email"` does when you submit `not-an-email`. Tell me what a `type="text"` box would have given you instead (nothing).
3. **(Q1)** Add `<input type="banana" name="fruit">` to the gallery. Show me what the browser renders and what it submits, and explain why this fallback behavior exists.
4. **(Q3, Q4)** Grow `signup.html` from last section: add a radio group `plan` (`free` / `pro` / `enterprise`, with `free` pre-`checked`) and a checkbox `newsletter` with an explicit `value`. Submit twice — newsletter checked, then unchecked — and show me both URLs. Point out what happened to the `newsletter` key in the second one.
5. **(Q3)** Break your radio group on purpose: change one button's `name` to `plann` and show me the wrong behavior in the UI. Fix it, and tell me the rule that groups radios.
6. **(Q4, Q5)** Add `<input type="hidden" name="source" value="training">` to `signup.html`. Submit and show me the pair in the URL. Then open DevTools, find the hidden input in the Elements panel, and tell me in one sentence why `hidden` must never be used for anything secret.
