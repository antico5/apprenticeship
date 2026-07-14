*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 5: Generics & the utility types you'll use · reading time ~20–35 min · run every example with tsx.*

You have a `User` type. Now the app needs three near-relatives of it. A form-in-progress needs "a `User` where every field is optional," because the user hasn't filled them all in yet. A list view needs "just the `id` and `name` of a `User`." An API response needs "a `User` without the `password`." You *could* hand-write three more interfaces — and the first time someone renames a field on `User`, all three silently drift out of sync, and the bug ships. Or you could *derive* the three from `User`, so they update automatically the moment `User` changes. That deriving is what utility types do, and it's one of the highest-leverage habits a junior can pick up: your types get a single source of truth instead of four copies rotting at different rates.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. Why is hand-copying a type into a slightly-different variant a bug waiting to happen — and what does "derive, don't re-declare" mean?
2. How do you make every field of a shape optional (`Partial`) — or the reverse (`Required`)?
3. How do you build a *subset* of a shape's fields (`Pick`) or the same shape *minus* a field (`Omit`)?
4. How is `Record<K, V>` a utility type, and what does it build?
5. How do you grab the return type of a function you already wrote (`ReturnType`) without re-typing it by hand?
6. Roughly, what *powers* these utilities under the hood — and why aren't you learning to build them today?

Throughout, one shared source of truth:

```ts
interface User {
  id: string;
  name: string;
  email: string;
  password: string;
  age: number;
}
```

---

## The problem: shapes that drift

> **You need a variant of `User` — optional fields, or fewer fields. The obvious move is to copy `User` and tweak the copy. Why is that the wrong move?**

Because a copy has no link to the original. Write `interface UserUpdate { id?: string; name?: string; … }` by hand and it's correct *today*. Then a teammate adds `phoneNumber` to `User`, or renames `email` to `contactEmail`. `User` changes; your copy doesn't. Nothing errors — the copy is still a valid type, just a *stale* one — and the mismatch surfaces later as a runtime bug or a confusing type error three files away. Multiply by the three or four variants a real entity spawns and you've got a maintenance tax that compounds every time the shape moves.

The fix is to treat `User` as the one source of truth and *compute* every variant from it. When `User` changes, every derived type changes in lockstep, automatically. Utility types are the ready-made computations for the handful of variants you actually need. Here are the six that cover the vast majority of real work.

---

## `Partial<T>` and `Required<T>`: flip optionality

> **You want "a `User`, but every field optional" — for a patch, a draft, a partial update. Without rewriting the shape, how?**

`Partial<T>` takes a type and makes every property optional:

```ts
type UserUpdate = Partial<User>;
// equivalent to: { id?: string; name?: string; email?: string; password?: string; age?: number }
```

Its canonical use is an update function — you pass only the fields you're changing:

```ts
function updateUser(id: string, changes: Partial<User>): void {
  // changes might be { name: "Ana" } or { email, age } or {} — all valid
}

updateUser("u1", { name: "Ana" });        // ok — just one field
updateUser("u1", { age: 31, email: "a@x" }); // ok — a couple
updateUser("u1", { role: "admin" });       // Error: 'role' isn't a key of User
```

Note the last line: `Partial<User>` makes fields *optional*, not *anything-goes*. You can supply fewer keys, but every key you do supply must be a real `User` field with the right type. That's the whole point — looser about presence, still strict about correctness. And when `User` gains a field, `Partial<User>` gains it as an optional too, for free.

`Required<T>` is the mirror image — it strips optionality off, making every field mandatory. You reach for it less often, but it's the exact tool when you've validated a draft and now want to assert "every field is definitely present":

```ts
interface DraftPost { title?: string; body?: string }
type FinishedPost = Required<DraftPost>;  // { title: string; body: string } — both now mandatory
```

---

## `Pick<T, K>` and `Omit<T, K>`: subset and minus-a-field

> **The list view needs only `id` and `name`. The API response needs everything *except* `password`. Two ways to carve a smaller shape out of a bigger one.**

`Pick<T, K>` keeps only the keys you name; `Omit<T, K>` keeps everything *but* the keys you name. They're two routes to the same destination — choose whichever names fewer fields:

```ts
type UserListItem = Pick<User, "id" | "name">;
// { id: string; name: string }

type SafeUser = Omit<User, "password">;
// { id: string; name: string; email: string; age: number } — password gone
```

`SafeUser` is the one you'll write most: the shape you send to the client after scrubbing the secret field, derived so that a new field added to `User` is automatically included (and a new *secret* field is a one-word addition to the `Omit`). The keys you pass are checked — `Pick<User, "nombre">` errors because `nombre` isn't a `User` key — so you can't misspell your way into a silently-wrong type. Reach for `Pick` when you want a *few* of many fields, `Omit` when you want *most* of them minus a couple. Both beat re-typing the shape, and both track `User` as it evolves.

---

## `Record<K, V>`: build an object type from keys and a value

> **You met `Record` last section as the typed dictionary. Why is it filed under "utility types"?**

Because it's the same kind of ready-made computation as the others — it *constructs* an object type rather than transforming an existing one. `Record<K, V>` builds "an object with these keys, each holding this value type." Its highest-value form pairs a literal-union key with a value shape, giving you a checked, exhaustive table:

```ts
type Role = "admin" | "editor" | "viewer";

const permissions: Record<Role, { canEdit: boolean; canDelete: boolean }> = {
  admin:  { canEdit: true,  canDelete: true },
  editor: { canEdit: true,  canDelete: false },
  viewer: { canEdit: false, canDelete: false },
};
```

Every role must appear (miss one and it won't compile), each value must match the shape, and adding a fourth `Role` breaks the object until you handle it — the same exhaustiveness safety net as before. That's why it belongs here: like `Pick` and `Omit`, it lets a change in one place (the `Role` union) ripple correctly through everything derived from it.

---

## `ReturnType<F>`: the type a function hands back

> **You wrote a function that returns a rich object. Elsewhere you need a variable of exactly that return type. Do you hand-copy the shape — or ask the function?**

Ask the function. `ReturnType<F>` extracts the type a function returns, so you never restate it:

```ts
function createUser(name: string, email: string) {
  return { id: crypto.randomUUID(), name, email, createdAt: new Date() };
}

type NewUser = ReturnType<typeof createUser>;
// { id: string; name: string; email: string; createdAt: Date } — derived, never typed by hand

function logUser(u: NewUser): void {
  console.log(u.id, u.createdAt);
}
```

Read `typeof createUser` as "the type of the function value `createUser`" — you need it because `ReturnType` wants the function's *type*, and `createUser` on its own is a value. (This runtime-`typeof` vs type-level-`typeof` distinction is one of the awareness-only bits below.) The win: `createUser` is the single source of truth for that object's shape. Add a `role` field to what it returns and `NewUser` grows a `role` automatically — no second edit, no drift. This pairs beautifully with inference: you let the function's body *define* the shape, then derive the type from it, so the type and the code can never disagree.

Its sibling `Parameters<F>` does the same for a function's argument list (giving you a tuple of the parameter types) — reach for it far less often, but know it exists so you recognise it in a signature.

---

## Where these come from (awareness only)

> **These utilities feel like magic. Are they built into the compiler, or could you write them yourself?**

You could write every one of them yourself, and one day you will. They're ordinary TypeScript, built from a small kit of **type-level operators**: `keyof` (the union of a type's keys), type-level `typeof` (the type of a value, as you just used with `ReturnType<typeof createUser>`), **mapped types** (transform every key of a type — how `Partial` adds `?` to each), **conditional types** (a type-level `if`/`else` — how `ReturnType` says "if it's a function returning `R`, give me `R`"), and **template-literal types** (build string-literal types by interpolation). That's the whole "type-level programming" layer.

This chapter teaches you to *use* the ready-made utilities, not to build them — that machinery is a later concern, and you'll be productive for a long time before you need it. For now: know the words exist, know these five power the utilities you just learned, and don't reach for them yet. When a library's types look like sorcery, this is the sorcery — and it's learnable, later.

---

## The mental model to keep

> **Don't re-declare shapes — *derive* them. Every type should have one source of truth (usually one `interface`), and every variation of it is computed with a utility type so it can never drift: `Partial<T>` / `Required<T>` flip optionality, `Pick<T, K>` / `Omit<T, K>` carve a smaller shape out of a bigger one, `Record<K, V>` builds a checked table from keys and a value type, and `ReturnType<typeof fn>` reads a shape straight off the function that produces it. Copy-paste is how types rot; a utility type is how they stay in sync. Under the hood these are built from `keyof`, mapped types, and conditional types — real, learnable TypeScript you'll write eventually, but not today.**

The habit to build: the moment you catch yourself typing out a shape that's *almost* another shape you already have, stop — there's a utility type for that, and using it means the two shapes update together forever.

---

## Exercises — show me

Start every file from the shared `User` interface above. Create each `.ts` file and run `tsx <file>`; for the type-error tasks, run `tsc --noEmit <file>` and show me the error text.

1. **(Q1, Q2)** Write `function updateUser(id: string, changes: Partial<User>)`. Call it with just `{ name: "Ana" }`, then with `{ age: 31, email: "a@x.com" }`, then with `{ role: "admin" }` — and show me which call errors and why. One sentence: what does `Partial` loosen, and what does it keep strict?
2. **(Q3)** Derive `SafeUser = Omit<User, "password">` and `UserListItem = Pick<User, "id" | "name">`. Make one value of each and hover it to show me the fields. Then add a `phoneNumber` field to `User` and show me — without touching the derived types — that `SafeUser` gained it and `UserListItem` didn't. That's the whole point; say it back to me.
3. **(Q3)** Try `Pick<User, "nombre">` and show me the compile error. Why can't you `Pick` a key that doesn't exist?
4. **(Q4)** Build a `Record<Role, { canEdit: boolean; canDelete: boolean }>` for `Role = "admin" | "editor" | "viewer"`. Fill all three, then add `"owner"` to `Role` and show me the object failing to compile until you add the `owner` entry. What safety did that just buy you?
5. **(Q5)** Write a function that `return`s an object with at least three fields (let inference type it — no return annotation). Derive `type X = ReturnType<typeof yourFn>` and write a second function that takes an `X`. Add a field to the returned object and show me `X` growing it automatically. One sentence: why did you need `typeof` in front of the function name?
6. **(Q6)** No code. In your own words, name the five type-level tools that power these utilities, and say why you're *using* the ready-made utilities today instead of writing your own.
