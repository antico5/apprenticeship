## `fetch` basics — the request you make yourself

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 3: fetch & browser APIs · reading time ~20–35 min · run every example.*

Back in Layer 3 you built a form, pressed the button, and the page **vanished** — the browser tore your document down and loaded whatever the `action` URL sent back. You even named it out loud: *a form submission is a full page transition.* That is the web's original mechanic, and it still works.

But it's not what you feel when you use the web today. You click the little heart on a photo and the count ticks up — no flash, no reload, the page stays exactly where it was. You type in a search box and results appear underneath as you go. Nothing navigated. So the page must have talked to the server **on its own**, in the background, and quietly patched the result into the DOM you already know how to edit.

That background conversation is `fetch`. And here's the reward you've been owed: everything you ground through in Part 1 — promises, `async`, `await` — was training for this one function. `fetch` is the first promise you'll reach for every single day.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. In Layer 3, submitting a form made an HTTP request but navigated the whole page. How does JavaScript make that *same* request without leaving the page?
2. `fetch` returns a promise — a promise of **what**?
3. Why does reading JSON out of a response take **two** `await`s and not one? What is each one waiting for?
4. What is the `Response` object, and what's the difference between "the response arrived" and "the body is ready"?
5. How does a `fetch` call map onto the request → response picture you built in Layer 3 — and where do you *watch* it happen?

---

## The pain: submit navigated; you want to stay

> **You know how to send an HTTP request from a page — a form does it. But a form drags the whole page away with it. How do you make the request and keep your page?**

Recall the shape of a form from Layer 3: `action` is a **URL**, `method` is GET or POST, and submitting mails an HTTP request to that URL. The browser then throws away your page and renders the reply. Great for "go to the results page." Useless for "update this one number in place."

What you want is a way to say, in JavaScript: *make an HTTP request to this URL, hand me back the response as data, and let me decide what to do with it* — maybe drop it into an element with the DOM skills from chapter 1, maybe not. No navigation. No page teardown. Just a request you fire and a response you catch.

That is exactly, and only, what `fetch` is.

---

## `fetch` returns a promise (this is the Part 1 payoff)

The simplest possible call — a GET request, because GET is the default:

```js
const promise = fetch("https://jsonplaceholder.typicode.com/todos/1");
console.log(promise); // Promise { <pending> }
```

Look at what you got back. Not the data. Not the response. A **promise**, still `<pending>`. And of course it is — the request has to travel across the network to a server somewhere and come back, which takes real time. Part 1 taught you the exact tool for "a value that isn't here yet but will be": you `await` it.

> **A promise of what, though?** `fetch` gives you a `Promise<Response>` — a promise that resolves to a **`Response` object**. Not your data. The response.

```js
const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
console.log(res.status);     // 200
console.log(res.ok);         // true
console.log(res.headers.get("content-type")); // "application/json; charset=utf-8"
```

`res` is the response half of the request → response pair you dissected in Layer 3, now as a JavaScript object you can poke at. `res.status` is the status code (200, 404, 500 — the numbers you first met reading HTTP). `res.ok` is a convenience boolean, `true` for any 2xx. `res.headers` is the response headers, read with `.get(name)`.

One rule from Part 1 carries straight over: `await` only works **inside an `async` function**. So every example in this chapter lives in one:

```js
async function load() {
  const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
  console.log(res.status);
}
load();
```

(The DevTools console lets you `await` at the top level as a convenience, and so does a `<script type="module">`. But wrapping your work in a named `async function` is the honest, portable habit — write it that way and it runs anywhere.)

---

## The two-stage delivery: the response now, the body later

Here is the part that confuses everyone once, so let's kill the confusion up front. You have the `Response`. You want the actual to-do item — its `title`, its `completed` flag. You reach for it:

```js
const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
const data = await res.json();   // a SECOND await
console.log(data.title);         // "delectus aut autem"
```

Two `await`s. Why? It feels like one round trip — why wait twice?

> **Because a response arrives in two stages, and `fetch` hands you the first stage the instant it's ready.**

Think about what actually comes back over the wire, in order:

1. First, the **status line and headers** — a small chunk. "200 OK, content-type is JSON, here's how long the body will be." This is enough to know *whether the request worked* and *what kind of thing is coming*.
2. Then, the **body** — the actual payload. This might be 40 bytes. It might be a 50-megabyte export that streams in for ten seconds.

`fetch` resolves its promise the moment stage 1 lands. That's deliberate and useful: you often want to make a decision — did it succeed? is it JSON? — **before** committing to download a body that could be enormous. So the first `await` gives you the `Response` (headers, status) as soon as they arrive; the body is still potentially in flight.

`res.json()` is the second stage. It does two jobs at once: it **reads the body to completion** (waiting for the rest to stream in, which is why it's async and returns its own promise), and it **parses that text as JSON** into a real JavaScript object or array. Hence the second `await`.

Say it as a sentence and it stops being weird:

- **`await fetch(...)`** → *wait for the response to show up* (status + headers).
- **`await res.json()`** → *wait for its body to finish downloading, and turn it into data.*

One trip, two things worth waiting for.

---

## A GET, end to end

Put it together into something you can actually run. This fetches one post from a public test API and drops its title onto the page using the DOM from chapter 1:

```js
async function showPost() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts/1");
  const post = await res.json();

  console.log(post);            // { userId: 1, id: 1, title: "...", body: "..." }
  document.body.textContent = post.title;
}
showPost();
```

To run it: make a file `app.html` with a `<script>` tag holding that code (or `<script src="app.js">` and put it in `app.js`), then serve the folder so the browser will run your script:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/app.html`, open DevTools, and watch the console log the whole `post` object, then the page's text become the title. You just made an HTTP request from JavaScript, received a response, parsed its body, and rewrote the DOM with it — no navigation, the page never flinched.

That endpoint returns a single object. Ask for the *collection* instead and you get an array — same two-await dance, then loop it with the array methods from Part 1:

```js
async function showTitles() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  const posts = await res.json();   // an array of 100 post objects

  const list = document.createElement("ul");
  for (const post of posts) {
    const li = document.createElement("li");
    li.textContent = post.title;
    list.append(li);
  }
  document.body.append(list);
}
showTitles();
```

Nothing here is new *except* `fetch`. The array, the loop, `createElement`, `append` — all yours already. `fetch` is just the doorway that lets real server data flow into skills you already have.

---

## This is the request/response you already know

Stop and connect the two halves of your head, because this is the whole point of the chapter.

In Layer 3 you learned to **read** HTTP in the DevTools **Network** panel: you submitted a form, clicked the request, and saw its method, its URL, its status, its payload. A `fetch` is the same HTTP request — you're just the one issuing it now instead of a `<form>`. So it shows up in **exactly the same place**.

Do this now, it's the most important habit in the chapter: with your `showPost` page open, open **DevTools → Network**, filter to **Fetch/XHR**, and reload. You'll see a row for `posts/1`. Click it:

- **Headers** — the request method (`GET`), the full URL, the status code (`200`), request and response headers. The same anatomy you read in Layer 3.
- **Response** (or **Preview**) — the actual JSON body the server sent, the raw material `res.json()` parsed for you.
- **Timing** — how long each stage took.

`fetch` did not invent a new kind of network traffic. It gave *you* the button. Whenever a fetch misbehaves for the rest of your career, the reflex is identical to the one Layer 3 drilled: **look at the actual request in the Network panel first.** It shows the truth of what left the browser and what came back — which beats guessing every time. (The debugger and this panel are your `console.log`-beaters; that thread runs through the whole unit.)

---

## `.json()` isn't the only way to read a body

JSON is what you'll want 95% of the time, because APIs speak JSON. But the body is just bytes, and the `Response` gives you several ways to read them — each async, each readable **once**:

- **`await res.json()`** — parse the body as JSON into objects/arrays. Your default.
- **`await res.text()`** — get the body as a raw string. Use it for plain text, HTML, or when you want to *see* exactly what came back before trusting it's JSON.
- **`await res.blob()`** — get it as binary (an image, a PDF). You'll rarely need this yet.

"Readable once" matters: the body is a stream, and reading it drains it. Call `res.json()` and *then* `res.text()` on the same response and the second one throws — the stream's already empty. Pick one reader per response.

A debugging trick worth banking now: when `res.json()` blows up with a confusing parse error, swap it for `res.text()` and log the result. Nine times out of ten you'll find the server sent an HTML error page, or an empty body, instead of the JSON you assumed — and now you can *see* it instead of guessing.

---

## The mental model to keep

> **`fetch` is the form's submit button, but placed in your hands: it fires the very HTTP request you learned to read in Layer 3, and because that request takes real time, it hands you back a *promise* — the Part 1 tool for "not here yet." The value it resolves to is a `Response`, which arrives in two stages: `await fetch(...)` waits for the status and headers, and `await res.json()` waits for the body to finish and parses it. Two awaits, one round trip. No navigation — the response is now *data*, and what you do with it (patch the DOM, ignore it, store it) is entirely up to you.**

Hold that and the rest of the chapter is detail: how to send data instead of just asking for it, how to handle it when the server says no, and what else the browser lets your JavaScript reach.

---

## Exercises — show me

Work in a folder served with `python3 -m http.server 8000` (so the browser will run your scripts and requests behave like the real thing), and keep the JSONPlaceholder API — `https://jsonplaceholder.typicode.com` — open in another tab as your target. Put your JS in a `<script>` in an HTML file, or paste it straight into the DevTools console.

1. **(Q1, Q2)** Run `const p = fetch("https://jsonplaceholder.typicode.com/todos/1")` **without** `await` and log `p`. Show me what prints, and tell me in one sentence what kind of thing `fetch` handed back and why it isn't the data yet.
2. **(Q2, Q4)** Now `await` it into `res` inside an `async function`, and log `res.status`, `res.ok`, and `res.headers.get("content-type")`. Tell me which half of the Layer 3 request/response pair `res` represents.
3. **(Q3)** Add the second `await res.json()` into `data` and log `data.title`. Then explain to me, in your own words, what each of the two awaits was waiting for — and why one round trip needs two.
4. **(Q1)** Fetch the whole collection `.../posts`, and use a loop + `createElement`/`append` to render every post's title as an `<li>`. Show me the list on the page, and point out that nothing here is new except the one `fetch` line.
5. **(Q5)** With that page open, open **DevTools → Network**, filter to **Fetch/XHR**, reload, and show me the request row. Walk me through its method, URL, status, and the **Response** tab — and tell me how this is the *same* panel you used to watch a form submission in Layer 3.
6. **(Q4)** Replace `res.json()` with `res.text()` on the posts request and log the result. Show me what a body looks like *before* it's parsed, and tell me one debugging situation where reaching for `.text()` first would save you.
