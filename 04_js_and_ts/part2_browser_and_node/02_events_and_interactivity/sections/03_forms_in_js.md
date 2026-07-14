*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 2: Events & interactivity · reading time ~30–40 min · build every example in a real page.*

# Forms in JavaScript — taking over the submit

Back in [Layer 3, chapter 4](../../../../03_html_and_css/04_forms/index.md) you built a real signup form — `action`, `method`, `name=value` pairs, `required`, `type="email"`, `minlength` — and it *worked*, with zero JavaScript. Hit submit and the browser dutifully bundled every field into an HTTP request and navigated to a new page. That leaf planted a seed you should now feel germinating: *a form submission is just an HTTP request you already know how to read.*

But look at any application you actually admire. The signup doesn't flash white and reload. It validates as you type, with real sentences — "passwords don't match," "that username is taken" — not just a red border. It shows a spinner, keeps you on the page, and only then quietly saves. None of that is possible while the *browser* owns the submit. So the first thing we do is take the submit away from it. That single move — intercepting the submit — is the hinge this whole leaf turns on, and it's the direct payoff of every "…and the rest is JavaScript's job" note the forms chapter left you.

---

## Questions you'll be able to answer

Read with these in mind. By the end you should be able to answer each one in your own words — and in the exercises, prove it on your Layer 3 signup form.

1. How do you intercept a submission instead of letting the browser navigate away?
2. How do you read what the user typed — one field, and the whole form at once with `FormData`?
3. How do you do **live** validation in JS — the custom messages Layer 3 said were ours to build?
4. How do you show and hide error messages cleanly, without inline styles?

---

## Intercepting the submit

> **The browser reloads the page the instant a form is submitted. To handle it yourself — validate, show a message, later send it in the background — you first have to stop that reload. How?**

Two moves, and you already know both from the last two leaves. Listen for the `submit` event, and in the handler call `preventDefault()`:

```js
const form = document.querySelector('#signup');

form.addEventListener('submit', (event) => {
  event.preventDefault();     // the browser will NOT navigate away — you own it now
  console.log('submit intercepted; the page did not reload');
  // …validate, read values, (next chapter) send to a server…
});
```

That `event.preventDefault()` is the most important line in the leaf. The default action of a `submit` event *is* the navigation — the browser assembling the fields and requesting a new page (leaf 2's exact lesson). Cancel it, and the form data is still all there in the DOM, untouched, waiting for you. From this line forward, *you* decide what happens to a submission. (In the next chapter you'll `fetch` it to a server from right here; in this leaf you stop precisely at taking control, so the mechanics are clean.)

One subtlety worth getting right, because it's a common bug: **the `submit` event fires on the `<form>`, not on the button.** Listen on the form. Do *not* put a `click` listener on the submit button and think you've covered it — you'll miss the user who presses Enter inside a field (which submits the form without any button click), and you'll tangle yourself if there's more than one submit button. The form is the correct, complete target. This is also why Layer 3 was careful that the submit button is a real `type="submit"` and the Cancel button is `type="button"` — that chapter's "button type trap" is exactly what decides whether `submit` fires.

---

## Reading what they typed — values and `FormData`

> **The submission is yours. Now you need the data. How do you read one field's value — and how do you grab the *whole* form at once without listing every field by hand?**

For a single field, it's the DOM property you met in chapter 1: `input.value` is always the current text.

```js
const email = document.querySelector('#email');
console.log(email.value);              // whatever's typed in right now, as a string
```

Fine for one or two fields. For a whole form, reading each input by hand is tedious and fragile — add a field to the HTML and you have to remember to read it in the JS. The browser already knows how to gather an entire form (it does it on every plain submit); **`FormData`** hands you that same machinery:

```js
form.addEventListener('submit', (event) => {
  event.preventDefault();

  const data = new FormData(form);      // read every field, keyed by its `name`
  console.log(data.get('email'));       // one value by name
  console.log(data.get('username'));

  const values = Object.fromEntries(data); // → a plain object (Part 1's Object.fromEntries)
  console.log(values);                  // { username: "myUser", email: "myuser@example.com", … }
});
```

Read the load-bearing detail: `FormData` keys everything by the **`name` attribute** — the very same `name` from Layer 3 that named each value in the submitted `name=value` pairs. The chapter-4 seed and this leaf are the same idea from two sides: the browser bundles by `name`; now *you* bundle by `name`, doing by hand what the browser did for free — except now you can inspect it, transform it, validate it, and decide where it goes. `Object.fromEntries(data)` turns that bundle into an ordinary object (Part 1's objects chapter), which is usually the shape you want to work with and, next chapter, to send as JSON.

(Two footnotes you'll want later: a field with no `name` is invisible to `FormData` — another reason `name` matters — and a group of checkboxes sharing a `name` needs `data.getAll(name)` to get all the checked values, echoing Layer 3's shared-`name` insight.)

---

## Live validation — the messages Layer 3 said were ours

> **The [boundary leaf](../../../../03_html_and_css/09_styling_and_polish/sections/05_interactivity_without_js.md) put "custom validation messages / async checks" firmly in the ❌-JS column, and noted that `:invalid` styling is UX, never the logic. This is where we collect that debt. What does JS give us that `required` and `:user-invalid` couldn't?**

Two things HTML's built-in validation can't: **custom logic** and **custom words**. And, pleasingly, JS doesn't make you throw away the constraints you already wrote — it lets you *read the browser's verdict on them*.

Every form control carries a `validity` object — the **Constraint Validation API** — that reports, live, how it's doing against the exact chapter-4 rules (`required`, `type`, `minlength`, `pattern`):

```js
const email = document.querySelector('#email');

email.validity.valid          // true / false overall
email.validity.valueMissing   // failed `required`?
email.validity.typeMismatch   // failed `type="email"`?
email.validity.tooShort       // failed `minlength`?
```

So you don't re-implement email-shape checking — the browser still does it, from the HTML you already wrote — you just *read the result* and decide what to say and when to say it. That's the division of labour the boundary leaf drew: HTML holds the rules, JS runs the conversation.

Here's live email validation on `blur` (so nobody's scolded mid-word), turning the browser's verdict into your sentence:

```js
const email = document.querySelector('#email');
const emailError = document.querySelector('#email-error');

email.addEventListener('blur', () => {
  if (email.validity.valid) {
    email.classList.remove('is-invalid');
    emailError.textContent = '';
  } else if (email.validity.valueMissing) {
    email.classList.add('is-invalid');
    emailError.textContent = 'We need your email to send the invite.';
  } else if (email.validity.typeMismatch) {
    email.classList.add('is-invalid');
    emailError.textContent = "That doesn't look like an email address.";
  }
});
```

And now the thing pure HTML flatly *cannot* express — a rule that spans two fields. "Does the confirm-password match the password?" is not a property of either field alone; there's no HTML attribute for it. It is logic, and logic is ours:

```js
const password = form.elements.password;
const confirm = form.elements.confirm;
const confirmError = document.querySelector('#confirm-error');

function checkMatch() {
  const ok = confirm.value === password.value;
  confirm.classList.toggle('is-invalid', !ok);   // two-arg toggle: add if !ok, remove if ok
  confirmError.textContent = ok ? '' : 'Passwords do not match.';
}

confirm.addEventListener('input', checkMatch);   // live, on every keystroke in the confirm field
```

(`form.elements.password` is a tidy way to reach a field by its `name` — the same `name` again.) This is the concrete meaning of the ❌-JS row: not styling, but *logic and words*. Notice you'd still validate everything once more inside the `submit` handler before accepting it — live feedback guides the user, but the submit is the gate.

One professional line to carry from Layer 3, unchanged: **client-side validation is UX, never security.** Every check here makes the form pleasant; none of it protects anything, because anyone can open DevTools and delete it, or skip your page entirely and hit the server directly. The real bouncer lives on the server (a later layer). What you build here is courtesy, not defence — valuable, but don't confuse the two.

---

## Showing errors right — toggle classes, not styles

> **You need the red border and the message to appear and disappear. Should the JS set colors directly — `field.style.borderColor = 'red'`?**

No — and the reason is a discipline Layer 3 drilled: **styling lives in CSS; JavaScript's job is to flip a switch that CSS is watching.** That switch is a class. Define the *look* of an error once, in your stylesheet, using your existing tokens:

```css
.is-invalid { border-color: var(--color-danger); }
.error-text { color: var(--color-danger); font-size: 0.875rem; min-height: 1.2em; }
```

…and let JS do nothing but add or remove the class name:

```js
field.classList.toggle('is-invalid', hasError);   // one line — CSS supplies the appearance
```

Setting `field.style.borderColor` directly scatters design decisions (a color! a specific one!) across your JavaScript, fights your stylesheet's specificity, and means changing the error red later requires hunting through `.js` files instead of touching one token. `classList.toggle(name, condition)` — with the boolean second argument that adds when true and removes when false — is the entire pattern: **JS decides *whether*, CSS decides *how*.** (That `min-height` on the error text is a small kindness: it reserves the line's space so the form doesn't jump when a message appears — the layout-shift discipline from Layer 3, applied.)

On timing, one more callback: Layer 3's `:user-invalid` taught you not to greet users with a wall of red *before they've touched anything*. Same rule in JS — validate on `blur` (after they leave a field) or on `submit`, not on page load, and only start live-validating a field *after* its first blur. Being scolded before you've begun is bad manners whether the scold comes from CSS or from your code.

---

## The mental model to keep

> **`event.preventDefault()` on the form's `submit` is the moment the form stops being the browser's and becomes yours.** From there the pattern is a clean division of labour, all of it foreshadowed by Layer 3: `FormData` gathers the fields by their `name` (the same `name` that named the values on the wire); the browser's `validity` object still judges the rules you wrote in HTML, so you don't re-check email-shape — you just *read the verdict* and supply the human sentence and the timing; and you show it by toggling a **class**, never a style, because JS decides *whether* an error shows and CSS owns *how* it looks. HTML validation is the rulebook; JavaScript validation is the conversation — and neither is security.

---

## Exercises — show me

Use your Layer 3 signup form (copy it into a served page). Console and DevTools open.

1. **(Q1)** Add a `submit` listener that calls `preventDefault()` and logs a message. Fill the form, hit submit *and* press Enter inside a field — show me the page never reloads either way, and explain why you listened on the `<form>` and not the button.
2. **(Q2)** In that handler, build a `FormData` from the form and log both `data.get('email')` and `Object.fromEntries(data)`. Add a new field to the HTML *without* touching the JS and show me it appears in the object automatically — then say what made that work.
3. **(Q3)** Live-validate the email on `blur` by reading `email.validity`: a custom sentence for `valueMissing`, a different one for `typeMismatch`, cleared when valid. Show me the *words* changing — the thing pure CSS could never write.
4. **(Q3)** Add a confirm-password field and validate the **match** on `input` — the rule no HTML attribute can express. Show it going invalid as they diverge and healing as they align, and state in one sentence why this specifically had to be JavaScript.
5. **(Q4)** Wire all your error styling through an `.is-invalid` class and an `.error-text` span defined in CSS — no `style.…` anywhere in the JS. Reload with an empty required field and show me **nobody is scolded on load**; only after a blur does the red appear. One sentence: why toggle a class instead of setting the color, and why is none of this security?
