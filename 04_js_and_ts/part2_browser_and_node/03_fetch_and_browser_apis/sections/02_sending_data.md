## Sending data — POST, PUT, PATCH, DELETE

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 3: fetch & browser APIs · reading time ~20–35 min · run every example.*

So far your `fetch` has only ever *asked*: give me post 1, give me the todos. Every one was a GET, and GET — you learned this in Layer 3 — is for **reading**. It changes nothing. You could refresh it a thousand times and the world stays exactly as it was.

But real apps *write*. You post the comment, you rename the file, you delete the row, you check out. In Layer 3 you met the verb for that — **POST**, the sealed envelope, for creating and changing things — and then you hit a wall: you submitted a POST against a static file server and it answered **501, unsupported method**, because there was nobody home to *do anything*. This section is where you finally speak the full set of verbs from JavaScript. There's still a "nobody home" caveat with a test API, but you'll be sending real, correctly-formed requests — and you'll watch them leave.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. `fetch` defaulted to GET. How do you make it a POST, PUT, PATCH, or DELETE?
2. When you send JSON, what **three** things must you set on the request — and why does the server need the `Content-Type` header?
3. Why must you `JSON.stringify` the body — why can't you just hand `fetch` your object?
4. How do you send a *form's* worth of data with `FormData`, and when would you reach for that instead of JSON?
5. What do the status codes on the *response* — 200, 201, 204, 4xx — tell you about what happened?
6. What is this GET/POST/PUT/PATCH/DELETE-over-resources pattern actually called, and what's it a preview of?

---

## The pain: GET can only ask

> **A GET is a question. Where do you put the *data* when you want the server to store something new — a comment, a signup, a row?**

You answered the HTML version of this in Layer 3: the data rides in the **body** of the request, not the URL, and you reach for `method="post"`. `fetch` needs the same three facts spelled out — *which verb, what kind of data, and the data itself* — and it takes them in a second argument: an **options object**.

---

## The options object: filling out the envelope by hand

Everything beyond a plain GET goes in that second argument:

```js
const res = await fetch(url, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(payload),
});
```

Three keys, and each one is a piece of the envelope you already know from Layer 3:

- **`method`** — the HTTP verb. `"GET"` (the default), `"POST"`, `"PUT"`, `"PATCH"`, `"DELETE"`. This is the `method` attribute of a `<form>`, now a string you type.
- **`headers`** — labels on the envelope. The one that matters constantly is **`Content-Type`**, which tells the server *how to read the body you're sending*.
- **`body`** — the sealed contents: the actual data, as a **string**.

Let's take the two non-obvious ones seriously, because they're where beginners lose an afternoon.

### Why `JSON.stringify` — why not just hand it the object?

> **You have a JavaScript object. The body needs to be… a string. Why the conversion?**

Because an HTTP body is **text travelling over a wire** (bytes, really). Your `{ title: "hello", userId: 1 }` is a live thing in your program's memory — it exists only inside your running JavaScript. It cannot travel anywhere as-is. You have to **serialize** it: flatten it into a string the other side can reconstruct. `JSON.stringify(obj)` does exactly that, turning your object into the text `{"title":"hello","userId":1}`.

This is not a new idea — it's the Layer 3 idea in a new coat. A form body was the string `title=hello&userId=1` (the `name=value&…` format). A `fetch` body is the string `{"title":"hello","userId":1}` (JSON). **Same principle — a body is text — different format.** Hand `fetch` a raw object without stringifying and you'll ship the useless string `"[object Object]"`; that's the tell you forgot.

### Why `Content-Type` — the label that makes the string readable

> **The server receives a blob of text in the body. How does it know whether to read it as JSON, or as `name=value` form data, or as plain text?**

It can't guess, and it shouldn't. **You tell it** with the `Content-Type` header. `"application/json"` means "parse this body as JSON." If you send a JSON string but *forget* the header (or set the wrong one), a strict server will refuse to parse it and hand you back a 400 or 415 — the request left fine, but the recipient didn't know what language you were speaking.

And here's the callback that should click: this is `enctype` from the Layer 3 forms chapter. There, `enctype` on the `<form>` told the browser how to encode the body (`application/x-www-form-urlencoded` for text, `multipart/form-data` for files). Here, `Content-Type` tells the server how to *decode* it. Two ends of the same handshake — the label on the envelope's contents. You met it as a reader; now you're the writer.

---

## POST: create something

Putting it together — create a new post on the test API:

```js
async function createPost() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      title: "my first post",
      body: "hello from fetch",
      userId: 1,
    }),
  });

  console.log(res.status);        // 201
  const created = await res.json();
  console.log(created);           // { title, body, userId, id: 101 }
}
createPost();
```

Reading the response is the *same two-stage dance from section 1* — `await` the response, then `await res.json()` for the body. What's new is the number: **`201`**, not 200. In HTTP, 201 means **Created** — "I made the thing, and here it is (with the `id` I assigned)." A well-behaved API echoes the created resource back so you learn its server-assigned `id` without asking again.

> **An honest caveat, and a good one.** JSONPlaceholder is a *fake* API: it validates and answers correctly (you'll get your 201 and an `id` of 101), but it doesn't actually persist anything — go GET post 101 afterward and it's not there. This is the JS twin of the Layer 3 static-server 501: your request is completely real and completely correct; it's the *other side* that isn't fully doing the job. Building the side that really stores the data is the backend — Layer 5. For now, the Network panel is your proof the request went out perfectly formed.

---

## PUT, PATCH, DELETE: change and remove

The other verbs are the same shape — swap the `method`, adjust the URL to point at a *specific* resource:

```js
// PUT — replace resource 1 entirely with this new object
await fetch("https://jsonplaceholder.typicode.com/posts/1", {
  method: "PUT",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ id: 1, title: "replaced", body: "all new", userId: 1 }),
});

// PATCH — change just one field of resource 1, leave the rest
await fetch("https://jsonplaceholder.typicode.com/posts/1", {
  method: "PATCH",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "just the title, please" }),
});

// DELETE — remove resource 1 (usually no body needed)
const res = await fetch("https://jsonplaceholder.typicode.com/posts/1", {
  method: "DELETE",
});
console.log(res.status);   // 200 here; many real APIs answer 204
```

The distinction to keep:

| Verb | Means | Body |
|---|---|---|
| **POST** | create a new resource in a collection | the new thing |
| **PUT** | replace an existing resource *wholesale* | the complete new version |
| **PATCH** | modify *part* of an existing resource | just the fields that change |
| **DELETE** | remove a resource | usually none |

One response subtlety that trips people: **204 No Content**. Some APIs answer a successful DELETE (or PUT) with 204, meaning "it worked, and there's deliberately no body." If you blindly call `await res.json()` on a 204, it throws — you're trying to parse an empty body. So: on verbs that might return 204, check the status first and only read a body when there is one. (More on reading statuses defensively in the next section.)

---

## Sending a form's worth of data: `FormData`

JSON is the right default for talking to APIs. But sometimes you want to send **exactly what a `<form>` would send** — every named field, and crucially, **files** — straight from JavaScript, without hand-building an object. That's `FormData`.

Given a real form on the page (the `<form>` and `name` attributes from Layer 3), you can hoover up all its fields in one line:

```js
const form = document.querySelector("#signup");

form.addEventListener("submit", async (event) => {
  event.preventDefault();               // stop the Layer 3 navigation (chapter 2)
  const data = new FormData(form);      // grabs every named control, files included

  const res = await fetch("/api/signup", {
    method: "POST",
    body: data,                         // note: no JSON.stringify, no Content-Type
  });
  console.log(res.status);
});
```

Two things to notice, because they look like mistakes but aren't:

- **No `JSON.stringify`.** `FormData` isn't a plain object; it's a special body type `fetch` knows how to serialize itself.
- **No `Content-Type` header — on purpose.** When the body is `FormData`, the browser sets `Content-Type: multipart/form-data` *and* a unique boundary marker for you. If you set the header by hand you'll clobber that boundary and the server can't parse the parts. So with `FormData`, you stay out of the way.

And that word — `multipart/form-data` — is the exact `enctype` from Layer 3's file-upload trap. `FormData` is how you send a multipart body, including real file bytes from an `<input type="file">`, from JavaScript. **When to reach for it:** file uploads, or when you'd rather mirror a form's fields directly than assemble a JSON object by hand. **When to prefer JSON:** talking to a modern API, where structured JSON is the lingua franca.

Notice too that `event.preventDefault()` — from the events chapter — is what stops the browser's default form navigation so *your* `fetch` handles the submit instead. That's the modern pattern the Layer 3 forms lesson foreshadowed with "later, JavaScript will let a page intercept the submit and send the data itself." This is later. You're doing it.

---

## The shape of it all: this is CRUD, this is REST

Step back and squint at the verbs and URLs:

```
GET    /posts        → read the whole collection
GET    /posts/1      → read one
POST   /posts        → create one
PUT    /posts/1      → replace one
PATCH  /posts/1      → edit one
DELETE /posts/1      → remove one
```

Those four capabilities — **C**reate, **R**ead, **U**pdate, **D**elete — are **CRUD**, the four things you can do to stored data, and they're most of what any app does under the hood. When an app arranges them as HTTP verbs acting on **resources** addressed by URL (a *noun* like `/posts/1`, acted on by a *verb* like DELETE), that convention is called a **REST API**. It's the most common contract on the web for a frontend and a backend to talk.

You're currently standing on the **frontend** side of that contract, and — just like Layer 3 promised — you already understand it, because you learned to read the envelope before you learned to write one. The other side of the conversation, the program that actually receives these requests and *stores* the data, is the **backend**: `process`, files, and a hand-rolled HTTP server in the next chapter; real route handlers, a database, and Drizzle in Layer 5. For now, know the shape. You'll be building the recipient soon enough.

---

## The mental model to keep

> **Anything past a plain GET is you filling out the Layer 3 envelope by hand, in the options object: `method` is the verb (POST create, PUT replace, PATCH edit, DELETE remove), `headers` label the contents (`Content-Type: application/json`), and `body` is the sealed letter — which must be a *string*, so you `JSON.stringify` your object, because a body is text on a wire, not a live object. Reading the reply is the same two-await dance, but now the status *matters*: 201 Created, 204 No Content, 4xx you-did-something-wrong. Send a form or a file instead with `FormData` (no stringify, no manual `Content-Type` — the browser handles multipart). All of it together — verbs over URL-addressed resources — is CRUD dressed as a REST API: the contract between the frontend you're on and the backend you'll build.**

---

## Exercises — show me

Serve a folder with `python3 -m http.server 8000`, target `https://jsonplaceholder.typicode.com`, and keep **DevTools → Network** open the whole time — for writes, the Network panel is where you *prove* the request left correctly, since the fake API won't persist. Filter to **Fetch/XHR**, and for each request click it and read its **Payload** and **Response**.

1. **(Q1, Q2, Q3)** POST a new post (`title`, `body`, `userId`) to `.../posts`. Show me the `201` status and the returned `id`. Then, in the Network panel, show me the request payload — and tell me which line turned your object into that string, and which header told the server how to read it.
2. **(Q3)** Deliberately forget `JSON.stringify` — pass the raw object as `body` — and show me what actually gets sent in the payload. Explain in one sentence why the body needs to be a string.
3. **(Q1, Q5)** PATCH post 1 to change *only* its `title`, then DELETE post 1. Show me each response's status code and tell me what PATCH does that PUT wouldn't, and what a `204` on a DELETE would mean for whether you can call `res.json()`.
4. **(Q4)** Build a tiny real form (`<form id="signup">` with a couple of named inputs and a file input), add a `submit` listener that calls `event.preventDefault()` and POSTs a `new FormData(form)`. Show me the request in the Network panel and point out its `Content-Type` — then tell me why you did **not** set that header yourself.
5. **(Q4)** Take the same form's data and send it the *other* way — as JSON — by reading the fields and building an object. Show me both requests' payloads side by side and tell me one situation where you'd pick `FormData` and one where you'd pick JSON.
6. **(Q6)** Write down the six-line GET/POST/PUT/PATCH/DELETE table for a `/comments` resource. Tell me which letter of CRUD each verb is, and explain to me what "REST" and "the backend" mean in one or two sentences each.
