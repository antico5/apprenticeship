# Typing the DOM — where TypeScript can't see your HTML

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 6: TypeScript in practice · reading time ~20–35 min · run every example with tsx.*

In [Part 2](../../../part2_browser_and_node/index.md) you reached into the page constantly: `document.querySelector("#email")`, then `.value`, then a `click` handler that read `event.target`. Plain JavaScript ran all of it without a murmur. Turn TypeScript on and the exact same three lines light up red — not because your code is *wrong* (it ran fine), but because TS is pointing at a real gap in what it's able to know: **your HTML lives in a separate `.html` file the compiler never reads.** It has no idea whether `#email` matched an input, a `<div>`, or nothing at all. This leaf is that friction — where it comes from, and why the small ceremony it demands is worth paying.

One honest note before we start, because it breaks this chapter's pattern. DOM code needs a *browser* — there's no `document` in Node, so `tsx` can't run these examples the way it ran the last two leaves. So here you'll **type-check with `tsc`** (that's the star of this leaf — the red squiggles *are* the lesson) and **run by compiling to JavaScript and loading it in a page**, exactly the loop you used all through Part 2. `tsc` catches; the browser runs.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does `querySelector` return, and why does TypeScript force you to deal with `null`?
2. When TS can't tell what *kind* of element you selected, how do you tell it — and what's the difference between the generic form and an `as` cast?
3. How do you type an event handler, and how do you safely reach `event.target`?
4. `as HTMLElement` is everywhere in real DOM code. When is it honest, and when is it a cover-up?

---

## `querySelector` returns "maybe nothing"

> **`const input = document.querySelector("#email"); input.value = "";` — plain JS was fine with this. Why does TypeScript refuse?**

Because there are *two* separate problems packed into that one line, and TS is right about both. Take the first one now.

**The element might not exist.** `querySelector` is typed to return `Element | null` — and that `| null` is the "not found" case you met in Part 2. If nothing in the document matches `#email`, you get `null` back, and `null.value` is the single most common runtime crash in front-end code. Under `strictNullChecks` (the flag we cover fully next leaf), TypeScript will not let you pretend that can't happen:

```ts
const input = document.querySelector("#email");
input.value = "";   // Error: 'input' is possibly 'null'.
```

You handle it *once*, and the type system rewards you by remembering:

```ts
const input = document.querySelector("#email");
if (!input) throw new Error("#email not found"); // or: return
// below here, TypeScript has narrowed `input` to non-null
```

That `if (!input)` is [Chapter 4](../../04_narrowing_and_discriminated_unions/index.md) narrowing at work: the guard strips `null` out of the type for every line after it. This is the type system taking the Part-2 lesson — *always consider "what if it isn't there"* — and making it **mandatory**. You could forget before. Now you can't.

---

## `Element` doesn't have `.value`

> **You've handled `null`. TypeScript *still* complains about `.value`. What now?**

The second problem. After the null check, `input` is an `Element` — the generic base type every node shares. `Element` has the things *all* elements have: `.classList`, `.id`, `.getAttribute`, `.closest`. It does **not** have `.value`, because only *some* elements — inputs, selects, textareas — have a value at all. And from the string `"#email"` alone, TypeScript genuinely cannot tell that you selected an input rather than a `<div>`. So it refuses `.value` on a plain `Element`, and it's right to.

Now — here's the thing TS *can* do, and it's worth knowing because it changes when you need to intervene. It reads **tag-name** selectors:

```ts
document.querySelector("input"); // HTMLInputElement | null  — TS knows the `input` tag
document.querySelector("a");     // HTMLAnchorElement | null
document.querySelector("form");  // HTMLFormElement | null
```

TypeScript ships a built-in table from tag name to element type, so a tag selector gives you the *specific* type and `.value` just works (after the null check). But the moment your selector is a **class or an id** — `querySelector(".field")`, `querySelector("#email")` — the string tells TS nothing about the underlying tag. `.field` could be on anything. So it falls back to `Element | null`, and you're back with no `.value`. And that's *most* real selectors, because in real code you mostly select by class and id, not by bare tag.

---

## Telling TypeScript what you selected

> **You know `#email` is an input. TypeScript doesn't. How do you tell it — and which way keeps you honest?**

Two forms. They look similar; they are not the same, and the difference is exactly the `null` from three sections ago.

**The generic parameter — prefer this one:**

```ts
const input = document.querySelector<HTMLInputElement>("#email");
// type: HTMLInputElement | null
```

You pass the element type inside `<...>`. Crucially, it **keeps the `| null`** — so it still makes you handle "not found." You get the specific type *and* the honesty, for the same keystrokes.

**The `as` cast:**

```ts
const input = document.querySelector("#email") as HTMLInputElement;
// type: HTMLInputElement   — note: NO `| null`
```

This *asserts* the type — and quietly asserts **non-null** along with it, unless you write the fuller `as HTMLInputElement | null`. So the bare cast is really *two* promises at once: "it's an input" *and* "it definitely exists." That second promise is the easy one to forget, and it's the precise crash `strictNullChecks` was trying to save you from — you've cast the safety net away without noticing.

So the rule: **reach for `querySelector<HTMLInputElement>(...)` first.** It costs the same and it doesn't throw the null check away. Fall back to `as` for the DOM only when the generic genuinely can't express what you mean. (The next leaf makes this "`as` sparingly" rule general; the DOM is just where you'll bump into it most often.)

And where does the knowledge that `#email` is an input even come from? **You wrote the HTML.** That's real knowledge — it's just knowledge sitting in a `.html` file the compiler never parses. So *some* assertion here is entirely legitimate; you're encoding a fact you can see and it can't. The only question is which form you use, and whether you keep the null honesty while you do it.

---

## Typing events and `event.target`

> **`button.addEventListener("click", (event) => { ... })` — what *is* `event`, and why is `event.target` so annoying to actually use?**

The good news first, and it's genuinely good: the event is **already typed, for free.** `addEventListener` knows its own event names, so the callback's `event` is typed by which event you're listening for:

```ts
button.addEventListener("click", (event) => {
  event.clientX;        // number — it's a MouseEvent
  event.preventDefault();
});

input.addEventListener("keydown", (event) => {
  event.key;            // string — it's a KeyboardEvent
});
```

`"click"` types `event` as `MouseEvent`, `"keydown"` as `KeyboardEvent`, `"submit"` as the base `Event`, and so on — a built-in table from event name to event type. You write nothing and get `event.key`, `event.clientX`, `event.preventDefault()`, all checked.

Now the annoying part. **`event.target` is typed `EventTarget | null`** — deliberately, frustratingly wide. Why so wide? Because `target` is *whatever the event actually originated on*, and the type system honestly can't predict that. With event delegation — one `click` listener on a `<ul>` catching clicks on any `<li>` inside it — `target` might be the `<li>`, or a `<span>` nested in it, or the `<ul>` itself. `EventTarget` is the bare base with no `.value`, no `.tagName`, nothing useful. So to read anything off it, you must narrow or cast:

```ts
input.addEventListener("input", (event) => {
  const target = event.target as HTMLInputElement;
  console.log(target.value);
});
```

Two honesty notes on that cast:

- **`event.currentTarget` is usually what you actually mean.** `target` is the element the event *started on*; `currentTarget` is the element the listener is *attached to* (here, the `input`). When you want "the element I bound this handler to," `currentTarget` is the right one to reason about — though TypeScript types it `EventTarget | null` too, so you still cast. The win is *semantic*, not type-level: you're casting the thing you actually mean.
- **The cast is only honest if `target` really is that element.** In a simple handler bound directly to the input, it is. Under delegation, `target` might be a child, and casting it to the wrong type gives you `.value === undefined` at runtime while the type swears it's a `string` — the exact boundary lie from leaf 1, now wearing DOM clothes. The careful version *checks* first with `instanceof`, a real runtime narrowing from Chapter 4:

  ```ts
  list.addEventListener("click", (event) => {
    if (event.target instanceof HTMLButtonElement) {
      event.target.disabled = true; // narrowed by instanceof — no cast, no lie
    }
  });
  ```

  `instanceof` beats a blind `as` any time you're not *certain* what `target` is.

---

## `as HTMLElement` — the honest and the lazy

> **Open any real front-end codebase and you'll find `as HTMLElement` scattered everywhere. Is that a smell?**

Sometimes it's exactly right; sometimes it's someone clubbing the compiler quiet. There's one test that sorts them, and it's the same test that will govern *all* your `as` usage next leaf: **does the person writing the cast actually know something the compiler can't?**

- **Honest.** You wrote `<input id="email">` yourself, so `querySelector<HTMLInputElement>("#email")` (or a cast) encodes a fact that genuinely lives outside TypeScript's reach — in your HTML file. You can *see* it's an input; the compiler can't. You're signing for a fact you have.
- **Lazy, and dangerous.** Casting `event.target as HTMLInputElement` in a delegated handler where it might be a `<span>`. Reaching for `as any` to make a red squiggle vanish without understanding *why* it's there. Casting because the *real* type is inconvenient and you'd rather not deal with it. None of these encode knowledge — they suppress a warning that was trying to tell you something true, and the truth resurfaces at runtime, later, further away, harder to trace.

The one-sentence test, which carries straight into the next leaf: **a cast changes only what TypeScript believes about a value, never the value itself — so it's safe exactly when your belief is actually correct.** `as` is you overriding the compiler. Do it when you can see more than it can (you wrote the markup). Never do it to end an argument you don't understand.

---

## The mental model to keep

> **TypeScript can't read your HTML, so it can't know what `querySelector` matched: it returns `Element | null` — forcing you to handle "not found" (the Part-2 null, now made mandatory by `strictNullChecks`), and giving you only the generic `Element`, which has no `.value`. Tell it the specific type with `querySelector<HTMLInputElement>(...)` — prefer this, because it *keeps* the `| null` — rather than a bare `as`, which silently asserts non-null as well. Event objects come pre-typed by event name, but `event.target` is `EventTarget | null` and needs narrowing (`instanceof`) or an honest cast to be useful; `currentTarget` is often what you actually mean. `as HTMLElement` is legitimate exactly when you know something the compiler can't — you wrote the markup — and a cover-up whenever it's just silencing an error you haven't understood.**

---

## Exercises — show me

This leaf runs in the **browser**, not `tsx`. Write `.ts`, type-check with `tsc --noEmit` (the errors are the whole point — read them), then compile with `tsc` and load the emitted `.js` in a tiny HTML page with the matching elements, and show me the console. For each one, show me both the compiler's complaint and the fixed version running.

1. **(Q1)** `const el = document.querySelector("#email"); console.log(el.value);` — show me the *two* `tsc` errors (possibly `null`; `.value` doesn't exist on `Element`). Fix only the null one first, with an `if (!el) throw`, and show that error clear while the `.value` one remains. What did the guard do to `el`'s type?
2. **(Q2)** Now fix the `.value` error two different ways: once with `querySelector<HTMLInputElement>("#email")`, once with `as HTMLInputElement`. Show me that the generic version *still* forces you to handle `null` and the bare cast does *not*. Which do you prefer, and say why in one sentence.
3. **(Q3)** Wire up an `input` event listener and log `event.target.value`. Show `tsc` rejecting `event.target` (it's `EventTarget`). Fix it two ways — a blind `as HTMLInputElement`, and a safe `if (event.target instanceof HTMLInputElement)` — show both compile, and explain the exact situation in which the blind cast would burn you.
4. **(Q4)** Find or write one `as HTMLElement` that's honest and one that's a lie. For each, tell me the single question that decides which it is — and demonstrate the lie producing a runtime `undefined` while `tsc` stays completely green.
