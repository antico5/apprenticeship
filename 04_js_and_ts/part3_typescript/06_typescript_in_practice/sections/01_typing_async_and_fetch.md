# Typing async & fetch — the promise you make to the compiler

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 6: TypeScript in practice · reading time ~20–35 min · run every example with tsx.*

Back in [Part 2](../../../part2_browser_and_node/index.md) you wrote your first `fetch`. You `await`ed it, called `.json()`, pulled a `name` off the result, and it worked. It would *also* have worked if the server had sent back a phone book, a 500-error HTML page, or a single `null` — you'd just have found out later, somewhere downstream, when a line that expected a string got something else and fell over. Plain JavaScript never stood at the door and checked the mail.

Now you have types, and the obvious hope is that TypeScript *will* stand at that door. This leaf is half about how to type async code — a small, tidy set of rules — and half about the exact, specific place where that hope runs out. The two halves are the same lesson, and the second one is the more important: it's the reason the next leaf exists.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What type does an `async` function return, and what does `await` do to it?
2. What does a `fetch` call resolve to, and how do you type the JSON you pull out of it?
3. `res.json()` hands you a value typed `any`. What does that actually mean — and why is the type you write on it a *promise you're making*, not a fact the compiler checked?
4. How do you package this into a typed `fetch` helper you'll reuse — and what does the generic `<T>` buy you that it emphatically does *not*?

---

## Every `async` function returns a `Promise`

> **You wrote a function, put `async` in front of it, and returned a number. What's its return type?**

Not `number`. Watch:

```ts
async function loadCount(): Promise<number> {
  return 42;
}
```

Even though the body plainly `return`s `42`, the function's type is `Promise<number>`, not `number`. Putting `async` in front of a function does one mechanical thing to its type: it **wraps** whatever you return in a `Promise<...>`. Return a number, the caller gets `Promise<number>`; return nothing, they get `Promise<void>`; `throw`, and the promise *rejects* rather than the number never existing. You usually don't write the `: Promise<number>` annotation — TS infers it — but when you *do* annotate an `async` function's return type, it must be a `Promise<...>`, and forgetting that is a common first stumble.

The other half of the pair is `await`, which does the exact opposite — it **unwraps**:

```ts
async function main() {
  const count = await loadCount(); // count: number  (the Promise<number> unwrapped)
  console.log(count + 1);          // 43 — count really is a number here
}
```

Inside an `async` function, `await somePromise` turns a `Promise<T>` back into a `T`. `async` wraps on the way out; `await` unwraps on the way in. That symmetry is the whole type story of async code: a value spends its time in flight as `Promise<T>` and becomes a plain `T` the moment you `await` it.

If this shape feels familiar, it should — your Java background hands it to you free. A `Promise<T>` is Java's `CompletableFuture<T>`; `await` is its `.get()` that yields the `T`. You've reasoned about "a value that isn't here yet, wrapped in a box that will hold it" before. TypeScript just makes you write the box in the type.

---

## Typing what `fetch` resolves to

> **`await fetch(url)` — what's the type of what comes back?**

`fetch` is typed to return `Promise<Response>`. So:

```ts
const res = await fetch("https://api.example.com/me"); // res: Response
```

`res` is a `Response`, and `Response` is a *well-typed* object: `res.ok` is a `boolean`, `res.status` is a `number`, `res.headers` is a `Headers`, `res.json()` and `res.text()` are methods. Reach for any of them and you get autocomplete and checking. So far, TypeScript has your back completely — the **envelope** the data arrives in is fully typed and real.

Worth keeping from Part 2, because the types make it easy to forget: **`fetch` does not reject on a 404 or a 500.** A promise from `fetch` only rejects on a *network* failure — DNS died, connection dropped. An HTTP error status is a perfectly successful round trip that happens to carry bad news, so it *resolves*, with `res.ok === false`. The types won't remind you of this — `res` is a `Response` either way — so the check is yours to write:

```ts
const res = await fetch(url);
if (!res.ok) {
  throw new Error(`Request failed: ${res.status}`);
}
```

That `if` is doing genuine runtime work. Hold that thought — in a moment you'll see a line right next to it that only *pretends* to.

---

## The hole: `res.json()` is `any`

> **You've got the envelope. Now you want what's inside — `res.json()`. What type do you get, and why does this matter more than anything else in the leaf?**

```ts
const data = await res.json(); // data: any
```

`res.json()` is typed `Promise<any>`, so `await res.json()` gives you `any`. And `any`, from [Chapter 2](../../02_basic_types/index.md), is the type checker's **off switch**. A value typed `any` can be assigned to anything, can receive anything, and — the dangerous part — lets you access *any property at all* with zero complaint:

```ts
const data = await res.json(); // any
data.name;                     // fine
data.wingspan;                 // also fine
data.foo.bar.baz();            // TypeScript says nothing. Runtime says goodbye.
```

Every one of those is a compile error waiting to be a runtime crash, and TS waves them all through, because that's what `any` *is*: "stop checking this."

Now watch the move almost everyone makes to "fix" it — there are two spellings, and they are the same act in disguise:

```ts
// spelling one — annotate
const myUser: User = await res.json();

// spelling two — assert with `as`
const myUser = (await res.json()) as User;
```

Both take a value the compiler *never looked at* — an `any` straight off the wire — and pin the label `User` to it. And because `any` is assignable to everything, both compile without a whisper. From that line down, TypeScript treats `myUser` as a rock-solid `User`: full autocomplete, full checking, `myUser.name` is a `string`, the works — an entire edifice of type safety built on a foundation of *nothing you verified*. You didn't ask the data whether it's a `User`. You **told** the compiler it is, and the compiler, staring at `any`, believed you.

Here's the framing to carry out of this leaf. An `async` function *returns* a promise — and the type you write on `res.json()` *is* one too: an IOU. You're promising the compiler, "the bytes on this wire will match `User`." TypeScript can't verify that promise — the bytes don't exist until runtime — so it just writes the IOU down and trusts you. And everyone downstream trusts *it*. The day the server renames `name` to `fullName`, or returns `null` for a missing record, or ships an error object with a totally different shape, the promise is broken — but nothing catches it here. `myUser.name` is now `undefined` at runtime while its type still cheerfully says `string`, and your program limps forward *lying to itself* until it collapses somewhere far away, with a stack trace pointing nowhere near the actual crime.

This is not a flaw in TypeScript. It's an honest consequence of what types *are*: a compile-time fiction, **erased before your code runs** (the core fact from [Chapter 1](../../01_why_typescript/index.md)). Erased types cannot inspect data that only exists at runtime. And the network is runtime. So is the disk, the user, the clock, the environment. **TypeScript checks the code you wrote; it cannot check the world your code talks to.** Right at that seam — `res.json()` — the `if (!res.ok)` above was real; the `as User` beside it is a wish.

---

## So what's the honest move?

> **If annotating the fetch result is just a promise you can't keep, what should you write instead?**

You keep the type as a *hypothesis* until you've actually *checked* it — and there's a type whose entire job is "a value from outside, shape not yet established": `unknown`. The honest type for `await res.json()` is neither `User` (a wish) nor `any` (a wish with the alarms disabled) — it's `unknown`:

```ts
const data: unknown = await res.json(); // honest: we don't know yet
// data.name  // <- TypeScript now REFUSES this. Good. Prove it first.
```

And the work of turning that `unknown` into a `User` you can genuinely trust — *once, at the boundary, with a real runtime check* — is the whole of the [next leaf](./02_unknown_at_the_boundary.md). For this one, the discipline is smaller and exact: **know that every type you write on a `fetch` body is a claim, not a check.** Write it if it helps you think — but write it *knowing* it's an IOU, and know that the next leaf is where you learn to pay it.

---

## A reusable typed `fetch` — where the generic earns (and doesn't)

> **You'll call `fetch` a hundred times. Can you type the pattern once?**

Yes — and this is a nice callback to [Chapter 5](../../05_generics_and_utility_types/index.md)'s generics:

```ts
async function getJson<T>(url: string): Promise<T> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`Request failed: ${res.status}`);
  return (await res.json()) as T;
}

const myUser = await getJson<User>("/api/me");        // myUser: User
const posts = await getJson<Post[]>("/api/posts");    // posts: Post[]
```

The call sites are lovely — you name the type once in the `<...>` and everything downstream is typed. Keep this helper; it's worth having. But say the quiet part out loud: **this helper is concentrated promise-making.** The `return (await res.json()) as T` is the exact same unchecked assertion from two sections ago, only moved inside a function where it wears a uniform and looks official. The `<T>` makes the *call site* pretty; it does nothing to make the *data* real. A typed `fetch` helper is an ergonomics win, not a validator — pass it a `T` the API doesn't actually return and the compiler will never notice.

(The one honest line in the whole helper is the `if (!res.ok) throw` — that's real runtime work, catching the HTTP-error case `fetch` won't reject on. The `as T` beside it is not. Same file, same function, one real check and one wish, sitting inches apart — which is the perfect miniature of this entire leaf.)

The grown-up version of `getJson` takes a *validator* as an argument and runs it before returning, so the type is earned rather than asserted. That's precisely what the next leaf builds by hand, and what Zod (Layer 5) will hand you for free. For now: use `getJson<T>` for convenience, and never mistake the generic for a guarantee.

---

## The mental model to keep

> **An `async` function always hands back a `Promise<T>`; `await` unwraps it to `T` (it's Java's `CompletableFuture<T>` and `.get()`). `fetch` resolves to a fully typed `Response` — the envelope is real, and remember it doesn't reject on 404/500, only on network failure. But `res.json()` (like `JSON.parse`) hands you `any`, the type checker's off switch, and any type you write on that value — by annotation `: User` or assertion `as User` — is a *promise you make to the compiler*, not a fact it verified. Types are erased before runtime, so they cannot inspect data that arrives at runtime. The honest type for a fetch body is `unknown`; write a wished-for type if you must, but know it's an IOU — and the next leaf is where you learn to pay it.**

---

## Exercises — show me

Do these in `.ts` files. Keep one thing in mind the whole way, because it's the trap of this chapter: **`tsx file.ts` *runs* your code with the types stripped and nothing checked; `tsc --noEmit` is what actually *checks* the types.** Several of these only bite under `tsc` — `tsx` will happily run the lie. So for each, show me both the `tsc` verdict and the `tsx` run.

1. **(Q1)** Write an `async` function that returns a number. First annotate its return type as `number` and show me the `tsc` error; then fix it to `Promise<number>`. Now `await` it in another `async` function and log the unwrapped value. In one sentence: what did `async` *add* to the type, and what did `await` *remove*?
2. **(Q2)** `fetch` a real public JSON API. Log `res.ok` and `res.status`, and confirm (by hover or a deliberate wrong access) that `res` is typed `Response`. Then hit a URL that 404s and show me that `res.ok` is `false` while the promise **did not reject** — prove it with a `console.log` that runs *after* the `await`.
3. **(Q3)** `const data = await res.json()`. Show me that TS lets you write `data.totallyMadeUp.nonsense()` with no error at all. Now change it to `const myUser: SomeType = await res.json()` and read a field the API does *not* return; show that `tsc` stays silent and the runtime value is `undefined`. Explain, in your own words, why the compiler didn't catch the lie.
4. **(Q4)** Write `getJson<T>`. Call it twice with different `T`s and show the call sites are clean and typed. Then deliberately call it with a `T` that does *not* match what the endpoint returns, and prove the compiler never notices. State the rule: what does the `<T>` buy you, and what does it not?
