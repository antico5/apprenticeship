# Discriminated unions: making impossible states impossible

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 4: Narrowing & discriminated unions · reading time ~20–35 min · run every example with tsx.*

Every screen that loads data is, at any instant, in exactly one of three states: still loading, loaded successfully, or failed. Model that badly and you ship the bug every app ships at least once — a spinner spinning *over* an error message, or `data.name` exploding because the data hasn't arrived yet and `data` is still `undefined`. Model it *well* and those situations don't merely get caught at runtime; they become impossible to even write down.

The tool is the **discriminated union**. It's built entirely out of the narrowing and literal types you already have, and it is — with no real competition — the single most useful TypeScript pattern you'll reach for as a junior. Loading screen, API response, form field, a message off a socket: same shape every time. Learn it once here and you'll use it on nearly every feature you build in Layer 5.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What's wrong with modeling state as one big object where every field is optional?
2. What is a discriminated union, and what makes the "discriminant" special?
3. How does switching on the tag hand you exactly the right fields — and stop you touching the wrong ones?
4. How do you model real loading/success/error state and API responses with one?
5. How does `never` make the compiler force you to handle every case?

---

## The bag of optionals, and the states that shouldn't exist

> **The obvious first move is one object with a flag and some maybe-there fields. What does that type actually permit?**

```ts
type MyUser = { id: number; name: string };

type State = {
  loading: boolean;
  data?: MyUser;
  error?: string;
};
```

It looks reasonable, and it's a trap. Count what it allows. Because every field is independent, this type says *yes* to all of these at once:

```ts
const a: State = { loading: true };                              // fine
const b: State = { loading: false, data: myUser };               // fine
const c: State = { loading: true, data: myUser, error: "boom" }; // ALSO fine — nonsense
const d: State = { loading: false };                             // fine — but is this "empty" or "errored with no message"?
```

`c` is loading *and* loaded *and* errored simultaneously; `d` is nothing at all. Neither can happen in reality, yet the type welcomes both — so every piece of code that reads a `State` has to defend against combinations that never occur, and the combinations nobody remembered to defend against are your bugs. Worse, the type gives you no help deciding: is it safe to read `data` here? Only if you've mentally cross-checked `loading` and `error` first, every single time, in every component. The type is **too loose**: it describes a wider world than your program actually inhabits. Any time you catch yourself reasoning "well, `data` should be there *if* `loading` is false and there's no `error`…", the type is making you do a job it should have done itself.

## The fix: one variant per state, joined by a shared tag

> **You don't want "a state with optional everything." You want "exactly one of three specific shapes." How do you say that?**

A union — one member per legal state — each carrying a shared field with a *different literal value*:

```ts
type RequestState =
  | { status: "loading" }
  | { status: "success"; data: MyUser }
  | { status: "error"; error: string };
```

That `status` field is the **discriminant** (or tag). It's special for three reasons, all of which you've already met: it sits on *every* member; it's a **literal type** (Chapter 3 — `"loading"` is its own type, not merely `string`); and its value is *different* in each member. Those three facts together are what let TypeScript use one check on `status` to know precisely which member it's holding.

And look at what's now impossible. `data` exists only on the success shape; `error` only on the error shape. There is no member with both, so the nonsense `c` from before won't even compile:

```ts
const bad: RequestState = { status: "loading", data: myUser, error: "boom" };
// Error: Object literal may only specify known properties…
```

You didn't add a validation *rule* to forbid the bad combination. You built a type in which the bad combination **cannot be described**. That's the whole game, and it has a name worth memorizing: **make illegal states unrepresentable.**

## Switching on the tag

> **You've got a `RequestState`. How do you render it without ever touching a field that isn't there?**

Check the discriminant — usually with a `switch`, which is the natural shape once there are three-plus cases:

```ts
function render(state: RequestState): string {
  switch (state.status) {
    case "loading":
      return "Loading…";
    case "success":
      return state.data.name; // data is guaranteed here
    case "error":
      return state.error;     // error is guaranteed here
  }
}
```

This is section 1's narrowing, driven by the tag. Inside `case "success"`, TypeScript has narrowed `state` to the one member with `status: "success"`, so `state.data` is present and fully typed — and `state.error` on that line would be a **compile error**, because that field doesn't exist on the success shape. The type system now enforces, at build time, the rule "only read `data` once you've confirmed success." An `if` / `else if` on `state.status === "…"` narrows identically; `switch` is just tidier for three branches.

This `render` function is, almost exactly, what a React data-fetching hook hands you in Layer 5 — an `isLoading` / `data` / `error` bundle you branch on. When you get there and it feels obvious, this is why: you'll already have built the type underneath it by hand.

## The shapes you'll build, over and over

Once the pattern clicks you start seeing it everywhere, because most "a thing that can be in one of several states" problems are the *same* problem:

- **An API result** that either worked or didn't:

```ts
type ApiResult =
  | { ok: true; data: MyUser }
  | { ok: false; status: number; message: string };
```

Here the discriminant is a boolean literal — `ok: true` vs `ok: false` — proving the tag doesn't have to be a string.

- **A form field**: `{ status: "pristine" } | { status: "valid"; value: string } | { status: "invalid"; message: string }`.
- **Loading / success / error**, as above — the one you'll write most.

Same skeleton every time: a shared tag, one variant per state, and the state-specific data living *only* on the variant that owns it.

The discriminant's *name* is a convention, not a keyword — TypeScript only requires that it's a literal-typed field shared across every member. You'll see `status`, `kind`, `type`, and sometimes `_tag` in real codebases; pick one and use it consistently. Favor a readable string literal over, say, a raw number: `status: "error"` tells you what a value is at a glance in a log or the debugger, where `status: 2` makes you go hunting for the legend.

## Exhaustiveness: making the compiler your checklist

> **Someone adds a fourth state next month. How do you guarantee every `switch` that handles this union gets updated — without hunting them all down by hand?**

With a `never` default. `never` is the empty type from Chapter 2 — the type with *no* values at all. Add this to the `switch`:

```ts
function render(state: RequestState): string {
  switch (state.status) {
    case "loading": return "Loading…";
    case "success": return state.data.name;
    case "error":   return state.error;
    default: {
      const _exhaustive: never = state; // only legal if state is 'never' here
      return _exhaustive;
    }
  }
}
```

Why it works: by the time control reaches `default`, TypeScript has narrowed away all three handled cases, so `state` has no possibilities left — its type is `never`, and assigning `never` to a `never` variable is fine. It compiles today. But add a fourth member — `| { status: "idle" }` — and *don't* update the switch, and now `state` in the `default` is `{ status: "idle" }`, which is **not** assignable to `never`:

```
Type '{ status: "idle"; }' is not assignable to type 'never'.
```

The error points straight at the switch you forgot. You've conscripted the compiler as a checklist: grow the union, and it walks you to every place that now handles it incompletely — *before* you run a single line. (This is the practical face of `never`; the deeper theory behind the empty type is a rabbit hole you can happily skip. This one pattern is the entire payoff for a junior.)

---

## The mental model to keep

> **When a value can be in one of several shapes, don't reach for one object with optional everything — that type describes impossible states and forces every reader to defend against them. Instead give each shape a shared, literal-typed tag, and let a `switch` on that tag narrow the union to a single member, handing you exactly — and only — the fields that member carries. Cap the switch with a `never` default and the compiler will refuse to let you forget a case the day the union grows. The goal, in four words: make illegal states unrepresentable.**

This is where the chapter converges. Section 1 gave you narrowing; section 2 let you write checks the compiler couldn't read; and here you *design the union* so that one plain check narrows it perfectly — the loading/success/error state you'll model on nearly every screen you build from Layer 5 onward.

---

## Exercises — show me

Run with `tsx file.ts`; type-check with `tsc --strict --noEmit file.ts`.

1. **(Q1)** Write the `State` bag-of-optionals above and construct the "impossible" value `{ loading: true, data: someUser, error: "boom" }`. Show me it compiles with no complaint, and tell me in one sentence why that's a problem.
2. **(Q2, Q3)** Rewrite it as the three-member `RequestState`. Try to construct that same impossible value and show me the error. Then write `render` with a `switch`, and show me that `state.error` inside `case "success"` is a compile error.
3. **(Q3)** Rewrite `render` using `if` / `else if` on `state.status` instead of `switch`, proving the narrowing isn't special to `switch`. One sentence: which reads better to you here, and why?
4. **(Q4)** Model one of your own: a form field with `pristine` / `valid` (carries a `value`) / `invalid` (carries a `message`) states, plus a function returning a display string for each. Show me it running with `tsx` for all three cases.
5. **(Q5)** Add the `never` default to your `render` and confirm it still compiles. Then add a fourth variant `{ status: "idle" }` to the union, *don't* touch the switch, and show me the exact error and where it points. Finally, fix it by handling the new case.
