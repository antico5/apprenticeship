# The `<form>` element — the envelope

*Part of Layer 3 — The Web's Materials · Chapter 4: Forms · reading time ~35–45 min · build every example in real files.*

Every page you've built so far has been a monologue. The server hands the browser a document, the browser paints it, and the user… reads. They can click a link — but a link only ever says *"give me a different page."* It carries no information about the user except which URL they picked.

Now think about the web you actually use. You *search*. You *log in*. You *post a comment*, *buy a thing*, *sign up*. Every one of those is the user sending data **back** — and long before JavaScript existed, HTML already had a complete mechanism for it. That mechanism is the form, it still underpins every login page and checkout on the internet, and — this is the part to hold on to — **understanding it now is understanding half of the backend layer in advance**. A form submission is just an HTTP request, and you already know what those look like.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. A plain HTML page, zero JavaScript — how does the user **send** something back to a server?
2. What do the `action` and `method` attributes on `<form>` mean, and what familiar thing is `action`?
3. What does a **GET** submission physically look like in the URL bar, and how does it connect to the query strings you met in chapter 1?
4. What does a **POST** submission do differently, and when do you reach for each?
5. What exactly gets transmitted when you submit — and what role does the `name` attribute play?
6. What happens to the page the moment you press submit?
7. How do you *watch* a form submission happen in the DevTools Network panel?
8. Why does `<input type="file">` need more than just POST — what is `enctype`, and what goes wrong without it?

---

## The pain: a read-only web

> **The user is looking at your page. They know something you don't — their search term, their email, their choice. How does that information get back to the server?**

Strip away everything modern and the problem is stark. HTTP, as you learned in chapter 1, is request → response. The *browser* asks; the *server* answers. So if the user wants to send you their email address, the browser must somehow package that address **into a request**.

You could imagine hacks — make a link for every possible input? Absurd. What's needed is a way to say: *here is a region of the page where the user may type and choose things, and here is where to send it all when they're done.*

That region is the `<form>` element.

---

## The envelope: `action` and `method`

Think of `<form>` as an **envelope**. Everything inside it (the inputs you'll meet in the next section) is the letter. The envelope itself carries exactly two pieces of addressing:

```html
<form action="/search" method="get">
  <!-- inputs go here -->
  <button>Send</button>
</form>
```

- **`action`** — *where* the submission goes. Look closely: it's a **URL**. The same species of thing you dissected in chapter 1 and have been writing in `href` ever since — absolute or relative path rules and all. A form is literally "when submitted, make an HTTP request to *this address*."
- **`method`** — *how* the data travels in that request. Two values matter: `get` and `post`. This little attribute is the seed of the entire backend layer, so let's take each seriously.

(If you omit them: `action` defaults to the current page's own URL, `method` defaults to `get`.)

---

## What actually gets sent: `name=value` pairs

Before GET vs POST, the more fundamental question:

> **What is the data, exactly? If the user typed "hello" into a box — what does the server receive?**

Every control inside the form contributes one **`name=value` pair**. The `value` is whatever the user typed or picked. The `name` comes from you, the author — the `name` attribute:

```html
<form action="results.html" method="get">
  <input name="q">
  <button>Search</button>
</form>
```

Type `web forms` into that box, submit, and what travels is:

```
q=web+forms
```

One pair: key `q`, value `web forms`. Two rules to burn in now:

- **No `name`, no submission.** A control without a `name` attribute is invisible to the server — the single most common "why is my field missing?!" bug in beginner forms.
- **`name` is the key the server will use to look the value up.** When you reach the backend layer, every framework you'll ever touch hands you submitted data as exactly this shape — a bag of key/value pairs addressed by these names. The `name="q"` you write today is the same `q` a server reads tomorrow. This shape *is* the contract between frontend and backend.

Notice the `+` in `q=web+forms`: values get **URL-encoded** — spaces become `+` (or `%20`), and characters like `&` or `=` that would break the format become `%`-codes. The browser encodes on the way out; servers decode on the way in. You don't do this by hand; you just need to not be surprised when you see it.

Multiple controls simply chain with `&`:

```
name=Ada&email=ada%40example.com&plan=pro
```

Look familiar? It should.

---

## GET: the data rides in the URL

> **You met `?key=value&key=value` in chapter 1, dangling off URLs. Who writes those?**

Mystery solved: **forms do** (mostly). With `method="get"`, the browser takes the pairs, glues them onto the `action` URL after a `?`, and navigates there:

```
results.html?q=web+forms
```

The submission *is the URL*. And here is the magic of that — **you can watch it happen with no backend at all.** Create these two files in `~/web/`:

```html
<!-- search.html -->
<form action="results.html" method="get">
  <input name="q">
  <button>Search</button>
</form>
```

```html
<!-- results.html -->
<p>Look at the URL bar. Your data made the trip.</p>
```

Serve the directory with the little local server from chapter 1, open `search.html`, type something, submit — and **read the URL bar**. There's your data: `results.html?q=whatever+you+typed`. The static server ignores the query string (it has no brain — that's precisely what the backend layer adds), but the *transport* is fully real. You just performed an end-to-end form submission and inspected the payload with your naked eye.

Because a GET submission is just a URL, it inherits every property of URLs:

- **It's shareable.** Copy the URL, send it to someone, they get the same results.
- **It's bookmarkable.** Save the search, rerun it forever.
- **It's re-runnable.** Refresh repeats it harmlessly.

That tells you exactly when GET is right: **reading, searching, filtering** — requests that *ask* for something and change nothing. Do a search on any big site and study the URL; you'll find your search term sitting in the query string, put there by a form (or by JavaScript imitating one).

And the same properties tell you when GET is *wrong*: would you want a **password** in the URL bar — in your browser history, in the server's logs, on the screen when someone glances over your shoulder? Would you want "purchase" to be something a refresh silently repeats?

---

## POST: the data rides in the body

> **So where do you put data that shouldn't be in a URL — secrets, or submissions that change things?**

With `method="post"`, the pairs don't touch the URL. They travel inside the **body** of the HTTP request — remember from chapter 1 that a request, like a response, can carry a body below its headers. Same pairs, same encoding, different compartment:

```
POST /signup HTTP/1.1
Content-Type: application/x-www-form-urlencoded

name=Ada&email=ada%40example.com&password=hunter2
```

The URL bar shows only the `action`; the data is in the sealed part of the envelope. (Not *encrypted* — that's HTTPS's job — but not plastered on the outside either.) POST is for requests that **create or change something, or carry secrets**: signing up, logging in, posting a comment, checking out. That's also why the browser asks "Resubmit form?" if you refresh after a POST — repeating a *change* is dangerous in a way repeating a *search* is not.

Now try it — and meet a very instructive failure. Change your form to `method="post"` and submit against the static server. You'll get an error page: something like **"501 — Unsupported method ('POST')"**. Read that error with respect. The static file server can *hand out* files, but a POST says "here is data, **do something** with it" — and there is nobody home to do anything. **That missing somebody is the backend**, and building it is a later layer. Your form is already speaking the full protocol; it's the other side of the conversation that doesn't exist yet.

The rule of thumb to keep, in one line each:

| | GET | POST |
|---|---|---|
| Data travels in | the URL (`?key=value&…`) | the request body |
| Visible in URL bar / history / logs | yes | no |
| Shareable & bookmarkable | yes | no |
| Safe to repeat (refresh) | yes | browser warns first |
| Use for | reading: search, filter, sort | writing: create, change, log in, secrets |

---

## Watching a submission in DevTools

> **The URL bar shows you GET. How do you see the whole request — including a POST body?**

The same way you first saw HTTP happen in chapter 1: the **Network panel**. Open DevTools → Network, submit your form, and click the request at the top of the list. Everything is there:

- the **method** (GET or POST),
- the full **URL**,
- for GET: a parsed, readable list of your query-string pairs (look for a "Payload" or "Query String Parameters" view),
- for POST: the same pairs shown as **form data** in the request payload — proof they traveled in the body, not the URL.

Make this a reflex now: *whenever a form misbehaves, look at the actual request first.* Wrong `name`s, missing fields, wrong method — the Network panel shows the truth of what left the browser, which beats guessing every time.

---

## One more setting on the envelope: `enctype`

> **The pairs travel as `name=value&name=value` — fine for text. But what about an input whose value is a whole *file*?**

The envelope has a third piece of addressing you haven't needed yet: **`enctype`**, the *encoding* of the contents. The default is `application/x-www-form-urlencoded` — which is just the official name for the `name=value&…` format you've been reading all along (you already saw it in the `Content-Type` header of the POST example above). It's a fine format for text, and the right default for almost every form you'll ever write.

But it physically cannot carry a file. A photo is not a short string you can glue between `&`s. For that, forms have a second encoding:

```html
<form action="/upload" method="post" enctype="multipart/form-data">
  <input type="file" name="avatar">
  <button>Upload</button>
</form>
```

`multipart/form-data` gives the envelope **compartments**: each control gets its own labeled section of the request body — text fields as text, and the file as its actual bytes with its filename attached. That's the whole intuition you need; the byte-level format is the browser's problem, not yours.

Now the trap — every fullstack developer walks into it exactly once, and you get to walk into it here, cheaply:

- **`file` with GET**: the data has to fit in a URL, so all that travels is the **filename** — `avatar=cat.jpg` — and not one byte of the file.
- **`file` with POST but no `enctype`**: same disappointment — the default encoding can only carry the name, and the server receives a file-less submission.

So the rule is one line: **`<input type="file">` demands `method="post"` *and* `enctype="multipart/form-data"`.** And you don't have to take it on faith — the Network panel shows you. Submit an upload form both ways and compare: with the right `enctype`, the request's `Content-Type` becomes `multipart/form-data` and the payload view shows the file riding along in its compartment; without it, you'll find a lonely filename string and nothing else made the trip. (As with POST earlier, the static server will answer 501 — but the request itself, payload and all, is fully real and fully inspectable.)

---

## What submit actually does to the page

One more thing you've certainly noticed but should now name: when you submit, **the browser navigates**. The current page is torn down and the browser loads whatever the `action` URL responds with, exactly as if you'd clicked a link. A form submission is a full page transition.

That's the honest, original mechanic of the web, and plenty of sites still work this way. (Later, JavaScript will let a page intercept the submit and send the data itself without navigating — that's one line of foreshadowing, and all you need for now.) When something flashes and vanishes the instant you press a button in this chapter's exercises — that's not a bug, that's navigation.

---

## The mental model to keep

> **A form is an envelope. `action` is the address on the front — a URL. `method` is how the contents travel: GET writes them on the outside of the envelope (the URL — readable, shareable, for asking), POST seals them inside the body (for changing things and for secrets). The contents are always the same: `name=value` pairs, and the `name`s you choose are the keys the server will read.** Submitting mails the envelope — a real HTTP request — and the browser navigates to the reply.

Hold that picture and you already understand the frontend half of every API you will ever build. The backend layer is just learning to be the recipient.

---

## Exercises — show me

Work in `~/web/` (e.g. `/home/myUser/web/`), serving it with the chapter-1 local server. These start the **signup form** you'll grow through the whole chapter.

1. **(Q1, Q2)** Create `signup.html` containing a form with `action="welcome.html"`, `method="get"`, one input named `email`, and a button. Create a minimal `welcome.html`. Walk me through the form tag and tell me what each attribute is for — and what kind of thing `action` is.
2. **(Q3, Q5)** Submit your form with a made-up email and **read me the resulting URL** from the URL bar, piece by piece: path, `?`, key, value. Point at where the key came from in your HTML.
3. **(Q5)** Delete the `name` attribute from the input, submit again, and show me what changed in the URL. Explain in one sentence why the data vanished.
4. **(Q3)** Add a second input named `nickname`, submit with values in both, and show me the two pairs joined by `&` in the URL. Then type a value **with a space in it** and show me what the browser turned the space into.
5. **(Q4)** Change the form to `method="post"` and submit against the static server. Show me the error page and explain what's missing — why could the server handle GET for this page but not POST?
6. **(Q6, Q7)** Put the method back to `get`. Open DevTools → Network, submit, and show me the request: its method, its URL, and the parsed query-string pairs. Then tell me what happened to the page itself when you pressed the button.
7. **(Q4)** For each of these, tell me GET or POST and *why*: a flight search; a password-change form; a link someone wants to share showing page 3 of results filtered by "shoes"; posting a comment.
8. **(Q7, Q8)** Create `upload.html`: a form with a single `<input type="file" name="avatar">` and a button. With DevTools → Network open, submit a small file twice against the static server — once with plain `method="post"`, once after adding `enctype="multipart/form-data"`. Ignore the 501 both times; show me the two request payloads side by side and point at the difference: what pitiful thing traveled in the first, and where the file's actual contents are in the second.
