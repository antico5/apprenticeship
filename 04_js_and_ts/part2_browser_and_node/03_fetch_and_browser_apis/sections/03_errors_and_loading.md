## Errors & loading states — the gotcha that bites everyone

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 3: fetch & browser APIs · reading time ~20–35 min · run every example.*

Here is a bug you are going to write. Not might — *will*, unless this section inoculates you now. You'll fetch a URL, wrap it in the `try`/`catch` you learned in Part 1, feel responsible and safe, ship it — and it will quietly break, because the server returned a **404** and your code sailed right past it as if nothing were wrong. No error. No catch. Just an empty screen and a confused you.

This is the single most surprising thing about `fetch`, and once you *get* it, you'll get it forever. So we're going to meet the trap head-on, learn the one check that defuses it, and then build the real thing that separates a toy from an app: a UI that honestly shows whether it's **loading**, **succeeded**, has **nothing to show**, or **failed**. Plus the one cross-origin wall — **CORS** — that stops requests before they even leave, and why you can't fix it from where you're standing.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. The server returned **404**. Why did my `fetch` *not* throw, and *not* land in my `catch`?
2. What's the difference between a **network error** and an **HTTP error**, and how does `fetch` treat each one?
3. How do you actually detect a failed request — what are `res.ok` and `res.status` for?
4. Where does `try`/`catch` go around a fetch, and what does it catch — and *not* catch?
5. How do you model the four real states of any data fetch in the UI: **loading, success, empty, error**?
6. Sometimes the browser blocks my request before it even leaves. What is **CORS**, and whose job is it to fix?

---

## The gotcha: `fetch` does not reject on 404 or 500

> **The server answered "404 Not Found." That's a failure, surely. So why is my promise happily resolved and my `catch` block never reached?**

Because — and this is the whole mental shift — from `fetch`'s point of view, **the request succeeded.** You asked a question; the server heard you, thought about it, and sent back a complete, valid HTTP response. That the response *says* "404" is a message *about your request*, not a failure *of* it. The conversation happened. The mail was delivered. The letter inside just says "no."

So `fetch` only **rejects** its promise when the conversation itself never happens — when there's no response at all. Any actual HTTP response, *whatever its status code*, is a **resolve**. 200 resolves. 201 resolves. 404 resolves. 500 resolves. The status code rides *inside* the resolved `Response`; it is not an exception.

Watch it with your own eyes:

```js
async function proveIt() {
  // this path does not exist → the server answers 404
  const res = await fetch("https://jsonplaceholder.typicode.com/posts/99999999");
  console.log("did we get here?", res.status);  // "did we get here? 404"
  console.log(res.ok);                          // false
}
proveIt();
```

You *get here*. No throw. `res.status` is 404 and `res.ok` is false, but execution walked right past as if all were well. If your code had gone straight to `await res.json()` and tried to render, you'd get an empty object or a parse error far downstream — miles from the real cause.

---

## The one check that defuses it: `res.ok`

The fix is one line, and it belongs on **every** fetch you ever write:

```js
async function getPost(id) {
  const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
  if (!res.ok) {
    throw new Error(`Request failed: ${res.status}`);
  }
  const post = await res.json();
  return post;
}
```

`res.ok` is `true` for any 2xx status and `false` for everything else. So the pattern is: **check `res.ok`; if it's false, `throw` yourself.** You are manually promoting "the server said no" into "an error my code will treat as an error." Once you throw, you're back in familiar Part 1 territory — a rejected path a `catch` can see.

Why `throw` rather than just `return`? Because it puts HTTP failures and network failures into the **same channel** — one `catch` handles both, and calling code doesn't need two different ways to ask "did this work?" One place, one failure path.

---

## Two families of failure

There are exactly two ways a fetch can go wrong, and they behave differently. Keep them straight:

| | **Network error** | **HTTP error** |
|---|---|---|
| What happened | no response at all — offline, DNS fails, connection refused, request blocked | a response *did* arrive, but its status is 4xx or 5xx |
| Example | wifi off; typo'd hostname; server down | 404 Not Found; 401 Unauthorized; 500 Server Error |
| What `fetch` does | **rejects** the promise | **resolves** the promise |
| How you catch it | `try`/`catch` catches it automatically | you must check `res.ok` and `throw` yourself |

The mistake everyone makes is assuming `try`/`catch` alone covers both columns. It does not. `try`/`catch` catches the **left** column for free. The **right** column is invisible to it until *you* convert a bad status into a throw. Do both, and every failure — no server, or a server saying no — flows to one place.

---

## `try`/`catch`: what it does and doesn't catch

Now wrap the whole thing the way Part 1 taught, and be precise about what each layer is doing:

```js
async function loadPost(id) {
  try {
    const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);   // HTTP error → into catch
    const post = await res.json();
    return post;
  } catch (err) {
    // reached by BOTH: network failure (auto-reject) AND the throw above
    console.error("Could not load post:", err.message);
    throw err;   // or handle it — see the UI states below
  }
}
```

- The `catch` **automatically** catches a **network error** (`fetch` rejected).
- The `catch` catches the error **you threw** on `!res.ok`.
- The `catch` does **not** catch a 404 *by itself* — the `if (!res.ok) throw` is the wire connecting the 404 to the catch. Remove that line and a 404 slips through untouched, exactly the opening bug.

That's the complete defensive skeleton. Internalize it and paste it everywhere.

---

## The four states of every real fetch

A `console.log` in a `catch` is fine for you. It is nothing to a *user*, who is staring at a screen wondering why it's blank. This is the leap from a script to an app: an honest UI is always in **exactly one of four states**, and you show which.

1. **Loading** — the request is in flight. Show a spinner, a skeleton, *something*. The worst UI is a frozen blank that gives no sign anything is happening.
2. **Success (with data)** — it worked and there's something to render. Render it.
3. **Empty** — it worked, status 200, but the payload is an **empty list**. A search with no hits, an inbox with no mail. This is *not* an error, and showing an error here is a classic bug. It deserves its own friendly message: "No results."
4. **Error** — a network or HTTP failure. Tell the truth, ideally with a way to retry.

Wired up with the DOM and events you already have:

```js
const output = document.querySelector("#output");

async function showPosts(userId) {
  output.textContent = "Loading…";                       // STATE: loading
  try {
    const res = await fetch(
      `https://jsonplaceholder.typicode.com/posts?userId=${userId}`
    );
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const posts = await res.json();

    if (posts.length === 0) {                             // STATE: empty
      output.textContent = "This user has no posts.";
      return;
    }

    output.innerHTML = "";                                // STATE: success
    for (const post of posts) {
      const li = document.createElement("li");
      li.textContent = post.title;
      output.append(li);
    }
  } catch (err) {                                         // STATE: error
    output.textContent = `Something went wrong: ${err.message}`;
  }
}
```

Run it three ways to *feel* all four states: a real `userId` (success), a `userId` with no posts like `999` (empty), and — flip your wifi off, or point it at a dead hostname — to force the catch (error). The loading text you'll see flash on every run.

Sit with how much bookkeeping this is for *one* request: a variable's worth of state, an `if` ladder, manual DOM updates, and you did it all by hand. Now imagine a page with a dozen of these, each needing its own loading/empty/error handling, each re-running when something changes. **This ache is deliberate.** It is precisely the pain [Layer 5](../../../index.md) resolves — React gives you a clean way to hold these states, and data-fetching libraries hand you loading/error/empty almost for free. You'll appreciate them *because* you felt this. Pain before abstraction; that's the whole method.

---

## CORS: blocked before it even left

One more failure has a personality all its own, and it confuses people for days because it looks like your code is broken when it isn't. You fetch a perfectly good URL on *another* site and the console lights up red:

```
Access to fetch at 'https://api.example.com/data' from origin
'http://localhost:8000' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

> **Your URL is right, the other server is up — so why won't the browser let you have the response?**

Because of the **Same-Origin Policy**, a browser security rule. An **origin** is the scheme + host + port together (`http://localhost:8000` — and note `:8000` and `:8001` are *different* origins). By default, JavaScript on one origin may freely talk to its *own* origin, but when it reaches out to a *different* one, the browser gets protective: it will make the request, but it **withholds the response from your JavaScript** unless the other server explicitly says "I allow this." The way a server says so is by returning a header — **`Access-Control-Allow-Origin`** — naming who's permitted. That permission system is **CORS**: Cross-Origin Resource Sharing.

The three things to burn in:

- **It's a *browser* rule, not a law of the network.** The same request from `curl`, or from your Node server, or from the DevTools console of a page already *on* that origin, works fine — no browser is policing it. CORS only guards JavaScript running in a page on a *different* origin. (JSONPlaceholder works in all your exercises precisely because it *does* send permissive CORS headers — it's built for browser demos.)
- **It's the *server's* job to fix, and you can't do it from the frontend.** No header you set on your `fetch` opens the gate; the gate is on the *other* side. When you hit CORS against an API you control, you fix it in the **backend** by sending the right `Access-Control-Allow-Origin`. Against an API you *don't* control, the real answer is usually to route through your *own* backend (which has no browser policing it) — another reason you'll want the backend layer.
- **It looks like a network error, not an HTTP error.** A CORS block makes `fetch` **reject**, so it lands in your `catch` — but the `err.message` is vague and the *real* explanation is the red CORS text in the **console**, not in your caught error. So: when a cross-origin fetch fails mysteriously, read the console message, and check the **Network** panel — the request is often right there with the response, which tells you the transport worked and only the *browser's handoff to your JS* was blocked.

That's the whole idea for now. CORS is a wall the browser builds around cross-origin responses, and the key is held by the server on the other side.

---

## The mental model to keep

> **`fetch` rejects only when the conversation never happened — no server, no network, blocked by CORS. If the server answered *at all*, even "404" or "500", that's a *resolved* promise carrying a bad status, so `try`/`catch` alone will not save you: you must check `res.ok` and `throw` yourself to route HTTP failures into the same catch as network failures. And a real UI is never just "data" — it's always in exactly one of four states: loading, success, empty, or error, and you show which. Managing that by hand for every request is the ache Layer 5 exists to relieve. CORS is a separate, browser-only wall around cross-origin responses that only the *other server* can open.**

---

## Exercises — show me

Serve a folder with `python3 -m http.server 8000`, target `https://jsonplaceholder.typicode.com`, and keep **DevTools → Console** and **Network** open. For the CORS exercise you'll run a *second* local server — instructions inline.

1. **(Q1, Q3)** Fetch a URL that 404s — e.g. `.../posts/99999999` — with **no** `res.ok` check, and log a line *after* the `await`. Show me that the line runs (no throw) and that `res.status` is 404 and `res.ok` is false. Explain in your own words why `fetch` considers this a success.
2. **(Q3, Q4)** Add `if (!res.ok) throw new Error(...)` and wrap the whole thing in `try`/`catch`. Show me the 404 now landing in the `catch`, and tell me what single line connected the bad status to the catch block.
3. **(Q2, Q4)** Force a *network* error: turn wifi off, or fetch a made-up hostname like `https://nope.invalid/x`. Show me it lands in the same `catch` **without** any `res.ok` check — and tell me which of the two failure families this is and why `try`/`catch` caught it for free.
4. **(Q5)** Build the four-state UI from this section against `.../posts?userId=1`. Then run it three ways and show me each state: a real user (success), `userId=999` (empty — prove you show "no posts", not an error), and wifi-off (error). Point at the moment the loading state is visible.
5. **(Q5)** In two sentences, tell me why "empty" must be handled separately from "error" — and give me a real screen where showing an error message for an empty list would be a bug.
6. **(Q6)** Reproduce a **CORS** block locally: serve `page.html` on `:8000` (`python3 -m http.server 8000`) and, from a *different* folder, serve a `data.json` on `:8001` (`python3 -m http.server 8001`). From the `:8000` page, `fetch("http://localhost:8001/data.json")`. Show me the red CORS message in the console. Then tell me: whose job is it to fix, why setting a header on *your* fetch won't help, and why the same request would work from `curl`.
