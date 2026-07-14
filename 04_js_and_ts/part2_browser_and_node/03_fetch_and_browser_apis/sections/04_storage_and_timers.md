## Storage & timers — the browser's memory and clock

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 3: fetch & browser APIs · reading time ~20–35 min · run every example.*

You've spent three sections making the page *talk to a server*. Now two smaller powers the browser hands your JavaScript directly — no server involved at all.

First: a **memory**. Right now, every variable you set dies the instant the page reloads. Pick a dark theme, refresh — light again. Type half a draft, hit refresh by accident — gone. There's clearly *some* place a website remembers your choices between visits, because real sites do. That place is `localStorage`, and it lives right there in the browser.

Second: a **clock**. How do you make something happen three seconds *from now*? Or tick every second, like a countdown? Your code has run top-to-bottom and stopped — you need a way to schedule work for *later*. That's `setTimeout` and `setInterval`.

We'll close with a one-line-each tour of the other everyday globals — `location`, `URL`, `navigator` — so you know they exist and what to reach for.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. My variables reset on every reload. How do I persist a little data **in the browser itself**?
2. `localStorage` vs `sessionStorage` — what's the difference, and when do I use each?
3. Storage only holds **strings** — so how do I keep an object or an array in it?
4. How do I run code **after a delay**, or on a **repeating tick** — and why must I clean up the repeating one?
5. What are `location`, `URL`, and `navigator`, in one line each?

---

## The pain: everything forgets on reload

> **The user picked "dark mode." They reload. It's light again, because the variable holding their choice died with the page. Where does a choice go to survive a refresh?**

Not in a variable — those live and die with the page's JavaScript. Not on the server, necessarily — that's a round trip for something trivial and personal. What you want is a tiny drawer, *in the browser*, keyed to your site, that outlives the page. The browser gives you exactly that: **Web Storage**.

---

## `localStorage`: a drawer that survives

`localStorage` is a key/value store. Both key and value are strings. Four methods and you know all of it:

```js
localStorage.setItem("theme", "dark");   // save
localStorage.getItem("theme");           // → "dark"   (or null if never set)
localStorage.removeItem("theme");        // delete one key
localStorage.clear();                    // wipe everything for this site
```

What makes it useful is what it *survives*: it persists across reloads, across closing and reopening the tab, across restarting the whole browser. It stays until your code removes it or the user clears their browser data. It is **scoped to the origin** (scheme + host + port, the same origin idea from the CORS section) — your site can't read another site's storage, and vice versa.

A theme toggle, end to end, using the DOM and events you already have:

```js
// on load: apply whatever was saved last time (getItem returns null if never set)
const saved = localStorage.getItem("theme");
if (saved) document.body.dataset.theme = saved;

// on click: flip it AND remember the choice
document.querySelector("#toggle").addEventListener("click", () => {
  const next = document.body.dataset.theme === "dark" ? "light" : "dark";
  document.body.dataset.theme = next;
  localStorage.setItem("theme", next);   // this line is what beats the reload
});
```

Set the theme, reload the page, and it holds. That one `setItem` is the difference between a toy and something that remembers you.

---

## `sessionStorage`: the same, but forgetful on purpose

`sessionStorage` has the **identical** API — `setItem`, `getItem`, `removeItem`, `clear` — with one difference in lifetime: it's scoped to the **tab session**. Close the tab and it's gone. Open your site in a second tab and that tab has its own separate `sessionStorage`.

When to use which:

| | `localStorage` | `sessionStorage` |
|---|---|---|
| Lives until | you delete it / user clears data | the tab closes |
| Shared across tabs | yes (same origin) | no — per tab |
| Reach for it when | preferences, saved drafts, a theme, "remember me"-ish flags | one-tab-only transient state: a multi-step form's progress, a "you were on step 3" marker |

Rule of thumb: if losing the data when the tab closes would annoy the user, it's `localStorage`; if the data only makes sense *for this visit in this tab*, it's `sessionStorage`.

---

## The strings-only trap — and `JSON.stringify` to the rescue

> **Web Storage holds only strings. But I want to save an object — a whole settings blob, a cached list. What happens if I just shove it in?**

Something quietly wrong:

```js
localStorage.setItem("user", { name: "Ada", plan: "pro" });
localStorage.getItem("user");   // → "[object Object]"   ← your data is gone
```

Storage stringified your object the dumb way and you got the useless `"[object Object]"` — the same tell you saw with an unstringified `fetch` body in section 2. And it's the *same fix*, which is the nice part: you already know it.

**On the way in, `JSON.stringify`. On the way out, `JSON.parse`.**

```js
const myUser = { name: "Ada", plan: "pro", visits: 3 };

localStorage.setItem("user", JSON.stringify(myUser));   // object → JSON string
// ...later, even after a reload...
const raw = localStorage.getItem("user");               // "{\"name\":\"Ada\",...}"
const restored = JSON.parse(raw);                       // string → object again
console.log(restored.name, restored.visits);            // "Ada" 3
```

`JSON.stringify` is the exact tool from the `fetch` body in section 2 — serialize a live object into text. `JSON.parse` is its mirror: take the text back and rebuild the object. Storage is text-only, so you translate on both sides. (One gotcha to respect: `JSON.parse` throws on malformed input, and `getItem` returns `null` for a missing key — and `JSON.parse(null)` gives `null`, not a crash — so read defensively when it matters.)

A few limits worth knowing, none of which you'll hit soon: storage is **synchronous** (a giant read can jank the page — keep it small), capped at roughly **5–10 MB** per origin, and — importantly — **any JavaScript running on your page can read it**, so it is *not* a vault. Don't store passwords or anything genuinely secret there.

---

## Timers: doing something later, or repeatedly

Your script runs once, top to bottom, and stops. To schedule work for *later*, the browser gives you two functions.

### `setTimeout` — once, after a delay

```js
const id = setTimeout(() => {
  console.log("three seconds have passed");
}, 3000);   // delay in MILLISECONDS, not seconds
```

`setTimeout(fn, ms)` runs `fn` **once**, after roughly `ms` milliseconds. Two things to lock in: the delay is in **milliseconds** (3000 = 3 seconds — off-by-1000 is a rite of passage), and it returns an **id**. That id is a handle to cancel the pending run before it fires:

```js
clearTimeout(id);   // "actually, never mind" — the callback won't run
```

### `setInterval` — repeat forever, until you stop it

```js
let count = 0;
const timerId = setInterval(() => {
  count += 1;
  console.log("tick", count);
}, 1000);   // fires every second, endlessly
```

`setInterval(fn, ms)` runs `fn` **again and again**, every `ms`, and does not stop on its own. It returns an id, and `clearInterval(id)` is the only thing that ends it.

> **Why does cleanup matter so much for `setInterval`? Because "forever" means forever.**

An interval you start and forget keeps firing even after you don't want it — after the user navigates away from that view, after the thing it was updating is gone. Start a second one without clearing the first and now *two* are running; do that in a loop and you've got a pile of invisible timers burning CPU and updating things that no longer exist. That's a **memory leak** and a class of bug that's maddening to chase. The discipline is simple and non-negotiable: **whatever starts an interval must hold its id and clear it when done.**

A start/stop counter makes the whole lifecycle concrete — DOM and events you already own:

```js
let timerId = null;
const display = document.querySelector("#count");
let n = 0;

document.querySelector("#start").addEventListener("click", () => {
  if (timerId !== null) return;                    // guard: don't stack intervals
  timerId = setInterval(() => {
    n += 1;
    display.textContent = n;
  }, 1000);
});

document.querySelector("#stop").addEventListener("click", () => {
  clearInterval(timerId);                          // the id is how we turn it off
  timerId = null;                                  // and we forget it, cleanly
});
```

Notice the guard (`if (timerId !== null) return`) and the reset to `null` — that's the "hold the id, clear it, forget it" hygiene in miniature. When you meet React in Layer 5, this exact "start a timer, and *clean it up* when the component goes away" is one of the first patterns you'll formalize — you'll recognize it because you did it by hand here.

One more, because you'll want it: **debounce**. `setTimeout` + `clearTimeout` together solve "wait until the user *stops* typing before firing a search," so you don't fetch on every keystroke:

```js
let pending;
searchBox.addEventListener("input", () => {
  clearTimeout(pending);                           // cancel the previous plan
  pending = setTimeout(() => runSearch(searchBox.value), 300);  // schedule a new one
});
```

Every keystroke cancels the last scheduled search and schedules a fresh one 300 ms out; only a *pause* lets one actually fire. That's the timers and the events chapter combining into a genuinely useful, everyday pattern.

---

## A one-line tour of the other everyday globals

The browser hands your JavaScript a handful of other objects you'll meet constantly. You don't need depth now — just know they exist and what each is *for*:

- **`location`** — the current URL, and the controls for it. Read `location.href` / `location.pathname` / `location.search` (there's your Layer 3 query string), or *navigate* by assigning: `location.href = "/thanks"`, and `location.reload()` to refresh.
- **`URL`** — a safe way to *build and pick apart* URLs instead of hand-splicing strings: `const u = new URL("https://x.com/search?q=shoes")` gives you `u.pathname`, `u.searchParams.get("q")` → `"shoes"`. This is the programmatic version of reading a query string with your eyes in Layer 3 — and the right way to add params to a `fetch` URL.
- **`navigator`** — information about the *browser and device* your code is running in: `navigator.onLine` (is there a connection?), `navigator.language` (`"en-US"`), and handy capabilities like `navigator.clipboard.writeText("copied!")`.

Each of these has real depth you'll draw on later; for now, filing them under "the browser describes *where* I am (`location`, `URL`) and *what* I'm running in (`navigator`)" is enough.

---

## The mental model to keep

> **The browser gives your JavaScript two powers with no server involved: a *memory* and a *clock*. The memory is Web Storage — `localStorage` (survives reloads and restarts, shared across tabs) and `sessionStorage` (dies with the tab), both string-only, so you `JSON.stringify` on the way in and `JSON.parse` on the way out for anything that isn't already a string. The clock is `setTimeout` (run once, later) and `setInterval` (run repeatedly) — both hand back an *id*, and for intervals that id is a responsibility: hold it and `clearInterval` it, because "forever" is a leak waiting to happen. Around these sit small globals — `location`, `URL`, `navigator` — that tell you where you are and what you're running in.**

---

## Exercises — show me

Work in a folder served with `python3 -m http.server 8000` and keep **DevTools → Console** and the **Application → Storage** panel open (that panel *shows* your `localStorage` keys live — inspect first, the thread from Layer 3).

1. **(Q1)** Build the theme toggle from this section: a button that flips `document.body.dataset.theme` and saves the new value with `localStorage.setItem`. Reload the page and show me the theme *holds*. Point at the single line that beats the reload, and show me the key sitting in the Application → Storage panel.
2. **(Q2)** Save one value to `localStorage` and another to `sessionStorage`. **Close the tab, reopen your page**, and show me which one survived and which vanished. Tell me, from that, when you'd pick each.
3. **(Q3)** Try `localStorage.setItem("user", myUser)` with `myUser` a real object, then `getItem` it — show me the `"[object Object]"` disaster. Then do it correctly with `JSON.stringify` in and `JSON.parse` out, reload, and show me the object coming back whole. Tell me why storage forced the round trip through JSON — and where you saw `JSON.stringify` earlier in this chapter.
4. **(Q4)** Write a one-shot `setTimeout` that logs after 2 seconds — then start a *second* one and `clearTimeout` it before it fires, proving it never runs. Tell me what unit the delay is in.
5. **(Q4)** Build the start/stop counter with `setInterval`/`clearInterval`. Then deliberately click **Start** twice without stopping, and show me what goes wrong. Add the `if (timerId !== null) return` guard and show me it fixed. Explain in one sentence why a forgotten `setInterval` is a bug.
6. **(Q5)** Use `new URL("https://example.com/search?q=shoes&page=3")` and show me `.pathname`, `.searchParams.get("q")`, and `.searchParams.get("page")`. Then log `location.href` and `navigator.onLine` for the page you're on, and tell me in one line each what `location`, `URL`, and `navigator` are for.
