# Built-in validation — the browser as first bouncer

*Part of Layer 3 — The Web's Materials · Chapter 4: Forms · reading time ~25–35 min · build every example in real files.*

Your signup form is complete, labeled, structured — and utterly gullible. Submit it empty: it goes. Email `banana`: goes. Age `-500`: goes. A form is an open door, and users — tired, hurried, confused, or occasionally malicious — will walk every kind of garbage through it. Something has to check.

The reflex you'll have all career is "that sounds like code." And eventually it is. But HTML gets you remarkably far first, declaratively, with attributes — and more importantly, this section ends with a truth about *where checking must ultimately live* that separates professionals from amateurs. It's the biggest idea in the chapter after GET/POST itself.

---

## Questions you'll be able to answer

1. How do you make a field mandatory, and what does the browser do when it's empty on submit?
2. How do you constrain a value's **length**, and a number's **range**?
3. What does `pattern` do, and when is it the right tool?
4. Which checks come free just from choosing the right `type`?
5. What exactly happens, step by step, when a submit fails validation — and how can you switch validation off to compare?
6. Why can client-side validation **never** be trusted for security — and what does that mean for every backend you'll ever build?

---

## `required`: the mandatory fields

> **Empty email, empty password — the submission is meaningless. How do you refuse it?**

One boolean attribute:

```html
<input type="email" id="email" name="email" required>
```

Try to submit with that field empty and the submission simply **doesn't happen**: no navigation, no request in the Network panel — the envelope never leaves. The browser focuses the first failing field and shows a message ("Please fill in this field"), localized to the user's language, with zero work from you. This attribute is the enforcement half of the convention you already adopted in the labels section — the asterisk *tells* the user, `required` *holds the door*. Ship both together.

`required` works across the toolbox: inputs, textareas, selects (where the trick is making your placeholder option `<option value="">— choose —</option>` — empty value means "nothing chosen yet," so `required` rejects it), one radio per group makes the *group* required, and a lone `required` checkbox is exactly how "you must accept the terms" works.

---

## Length and range

> **A one-character password? A username longer than a tweet? An age of -500?**

Two families of fences, matching the two families of values:

**Text-like fields** get `minlength` / `maxlength` — counted in characters:

```html
<input type="password" id="pass" name="pass" required minlength="8">
<input type="text" id="nickname" name="nickname" maxlength="30">
```

One behavioral asymmetry worth noticing when you build it: `maxlength` usually *prevents* typing past the limit (the box just stops accepting), while `minlength` complains only at submit time — one fence blocks entry, the other checks on exit.

**Numeric fields** (`number`, `range`, the date/time types) get `min` / `max` / `step`:

```html
<input type="number" id="seats" name="seats" min="1" max="10" step="1">
```

`min`/`max` bound the value — `-500` and `9999` now both fail, and the spinner arrows respect the fence. `step` sets the granularity: `step="1"` means integers, `step="0.5"` allows halves. Dates play too: a `type="date"` with `min="2026-01-01"` refuses earlier dates *and* grays them out in the picker. Declare the constraint; UI and enforcement both follow.

---

## `pattern`: shape-checking, in one attribute

> **A username that must be lowercase letters and digits only — no fence so far says that. Now what?**

`pattern` matches the field's whole value against a **regular expression** — a mini-language for describing the *shape* of text. Regex is a deep skill you'll build properly in the language layer; today you get a three-example taste and the concept, nothing more:

```html
<!-- exactly 4 digits (a PIN): -->
<input name="pin" pattern="[0-9]{4}" title="Exactly 4 digits">

<!-- lowercase letters/digits/hyphens, 3 to 16 of them (a username): -->
<input name="username" pattern="[a-z0-9-]{3,16}" title="3–16 lowercase letters, digits or hyphens">

<!-- two uppercase letters (a country code): -->
<input name="code" pattern="[A-Z]{2}" title="Two capital letters, like AR">
```

Reading key, and that's all we'll decode: `[...]` means "one character from this set," `{4}` means "exactly four of the previous thing," `{3,16}` means "between three and sixteen." The `title` attribute matters here — the browser weaves it into the error message, so the user learns *what shape* was expected instead of a generic "match the requested format." Use `pattern` for short, shape-y values (codes, usernames, postal codes); the moment you're tempted to write a monster pattern for something like an email, stop — that's the next heading's job.

---

## Free validation, revisited

Section 2 promised that picking the right `type` was free validation; now you can see it as part of one system. `type="email"` rejects values that aren't email-shaped, `type="url"` wants a URL, `type="number"` refuses letters outright — all without a single extra attribute. And the fences compose: an input can be `type="email"` *and* `required` *and* carry a `maxlength`, and the browser checks all of it. Declaring constraints next to the field they constrain — you'll meet this exact idea again with database schemas in a later layer; it's a good idea everywhere it appears.

---

## What failure looks like — and `novalidate`

> **Mechanically, what happens when you press submit on an invalid form?**

Step by step: the browser checks every control against every constraint. If all pass, the envelope leaves — navigation, request, as always. If any fail, it **blocks the submission entirely** — check the Network panel: *no request at all* — focuses the first invalid field, and shows its message. Fix, resubmit, repeat until clean.

Two footnotes for later chapters and layers: at any moment, valid and invalid fields are distinguishable to CSS via the `:valid` / `:invalid` pseudo-classes — you'll style them in chapter 9, one line, moving on. And the browser's built-in message bubbles can't be restyled; real products often replace them with their own messages via JavaScript — next layer.

For science, you can switch the bouncer off: `novalidate` on the `<form>` tag makes the browser skip all checking and submit anyway. It exists mostly for testing — and for us it's perfect: toggle it and watch garbage sail through to the query string. Which raises an uncomfortable question…

---

## The truth: validation here is UX, not security

> **If the browser blocks bad data, is the server safe?**

**No.** Read this section twice; it's the professional heart of the chapter.

Here's the flaw in "the browser blocks it": *whose* browser? All your `required`s and `pattern`s live in HTML that you handed to the client — and the client is entirely outside your control. `novalidate` was your first hint that checking is optional. But the deeper point is one you proved yourself in chapter 1: **you don't need a browser to make HTTP requests at all.** You have `curl`. So does everyone else.

Your form submits, say, `GET welcome.html?email=...&plan=...` with fences on every field. Watch how much `curl` cares:

```
curl "http://localhost:8000/welcome.html?email=banana&plan=stolen-enterprise&seats=-500"
```

Every constraint bypassed — not defeated, just *never consulted*. The request is well-formed HTTP, indistinguishable on the wire from a legitimate submission, and no attribute in any `.html` file was ever in the loop. Anyone can do this to any form on the internet, with curl or a dozen friendlier tools; on a real site, that request would carry a real attempt to create an account with garbage — or worse, with carefully *crafted* garbage. And recall the hidden-input caveat from section 2: even the values you set yourself are just suggestions once the request leaves your hands.

So what is all this validation *for*? **The honest user's experience.** Catching a typo'd email instantly, before a round-trip; explaining the password rule right at the field; never letting someone fill a long form only to be bounced by the server. That's valuable — genuinely, ship it always — but it's a courtesy for people playing fair, not a defense against those who aren't.

The rule, and it is absolute:

> **The client validates for convenience. The server validates for real. Every check that matters must be enforced again on the server, because the server is the only code the user can't modify or bypass.**

Plant this deep, because it *is* the backend layer's opening premise: when you build your first server, the first real thing you'll write after "receive the pairs" is "validate the pairs — trusting nothing." Frontend validation is the friendly bouncer at the front door who checks politely; the server is the vault door. Every professional codebase you'll ever touch has both, and every breach story that starts with "they just sent the request directly…" is someone who forgot the second.

---

## The mental model to keep

> **Constraints are declared next to the field, and the browser enforces them at the door: `required` for presence, `minlength`/`maxlength` for text length, `min`/`max`/`step` for numeric range, `pattern` for shape, and the `type` itself for format. A failed check means *no request at all*. But everything the browser enforces, the browser's user can skip — `curl` proved it — so client-side validation is a kindness to honest users, and the server must re-check everything.** UX at the front door; security in the vault.

---

## Exercises — show me

The finale for `signup.html` in `~/web/`. Keep DevTools' Network panel open throughout — half the point is watching requests *not* happen.

1. **(Q1)** Make `email` and `password` `required`. Submit the form empty: show me the browser's message, and show me in the Network panel that **no request was made**. Then show me the required `<select>` trick (placeholder option with empty `value`) refusing an unchosen country.
2. **(Q2)** Give the password `minlength="8"` and the nickname `maxlength="30"`. Demonstrate both — and show me the asymmetry: which fence stops you while typing, and which complains only at submit.
3. **(Q2)** Add a `seats` number input with `min="1" max="10" step="1"`. Show me `-500` rejected, `11` rejected, and the spinner refusing to leave the range.
4. **(Q3)** Add a `username` field with a `pattern` for 3–16 lowercase letters/digits/hyphens and a helpful `title`. Show me `Ada!` failing (with your `title` text in the message) and `ada-lovelace` passing. Read the pattern back to me piece by piece.
5. **(Q4)** With no extra attributes, show me `type="email"` rejecting `banana` and tell me two other types that carry built-in format checks.
6. **(Q5)** Add `novalidate` to the form tag and resubmit your worst garbage: empty required fields, `banana` email. Show me the query string proving it all went through, then remove `novalidate`.
7. **(Q6)** The big one. With validation back on, use `curl` against your local server to make the exact request your form *would* make — but with values that violate every constraint: bad email, out-of-range seats, illegal username. Show me the command and the server's response, then answer, in your own words as if to a client who asked "why do we validate twice?": what is client-side validation for, what is it *not* for, and who is the only one that can enforce the rules for real?
