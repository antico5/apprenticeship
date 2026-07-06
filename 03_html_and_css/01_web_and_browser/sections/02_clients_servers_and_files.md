# Clients, servers, and files — your first web server is a process

*Part of Layer 3 — The Web's Materials · Chapter 1: The Web & the Browser · reading time ~25–35 min · keep a terminal and browser open.*

The last lesson left you with a picture: your browser sends a text request, some computer sends back a text response. Fine — but that leaves the other end suspiciously vague. What *is* the thing that answers? Where does the HTML it sends actually come from? And the question that matters most for the next ten chapters: when you write an HTML file on *your* machine this week, how do you look at it?

The answers are shorter than you'd expect, and every one of them is a Layer 1 concept wearing a new hat.

---

## Questions you'll be able to answer

1. What do **client** and **server** actually mean — and why is "server" a role, not a kind of machine?
2. What is a web server, concretely, in terms you already own from Layer 1?
3. Where does the HTML in a response come from? What's the difference between a **static** site and a **generated** response?
4. What's the difference between opening a file with `file://` and being served it over `http://` — and why will that distinction start to matter?
5. What are `localhost` and a **port**?
6. How do you serve a directory from your own machine and watch the requests arrive, live?

---

## Client and server — two roles in a conversation

> **In every exchange from the last lesson, one side asked and one side answered. Do those sides have names?**

They do, and you'll use them daily for the rest of your career:

- The **client** is whoever *initiates* — sends the request. Your browser is a client. So is `curl`. So, later, will be your React app calling an API.
- The **server** is whoever *listens and answers* — receives requests, sends responses.

Notice what these words are *not*: they're not kinds of hardware. They're **roles in a conversation**, like "speaker" and "listener." The same machine can play both — and in about five minutes, yours will: your browser (client) will talk to a server that is *also your laptop*. When people say "a server" meaning a physical machine in a datacenter, that's shorthand for "a machine whose main job is playing the server role."

---

## A web server is just a program

> **Strip the mystique: what is the thing listening on the other end?**

It's a **process**. That's the whole answer, and Layer 1 already gave you everything in it.

A web server is a program — a file on disk, like `ls` was — that somebody started, and that now sits in the process list doing one job in a loop: *wait for a request, read it, figure out a response, send it, wait again.* If you ran `htop` on a real web server machine you'd see it sitting there — `nginx`, or `node`, or `python` — a process like any other, using memory and CPU like any other, killable like any other. "The website is down" very often means, literally: *that process stopped running.*

And where does the HTML it sends come from? In the simplest — and original — case:

> **It reads files from the filesystem and sends them back.**

That's it. The server process has a directory it considers its territory (its *root* directory — the word gets reused, same idea as `/`: the top of a tree). A request comes in for the path `/about.html`; the server takes its root, joins the path onto it, reads that file, and ships the bytes back as the response body with a `200`. The URL path *is* a file path — the connection you were promised in the last lesson, now literal:

```
request path:  /img/logo.png
server root:   /home/myUser/mysite
file read:     /home/myUser/mysite/img/logo.png
```

Request a file that isn't there? The server can't read it — so it answers **404 Not Found**. That famous code suddenly has a completely concrete meaning: *the path didn't map to a file.*

A site that works this way — every response is a file that already exists on disk, the same bytes for everyone — is called a **static site**. Everything you build in this unit is static, and static is not a toy: documentation sites, landing pages, portfolios, this training material itself — enormous amounts of the professional web are files on disk behind a server process.

But file away this seed for the backend layers: a server is a *program*, and programs can do more than read files. A server can **generate** the response on the spot — check who you are, query a database, and assemble HTML that exists for one request and then never again. Your bank's account page is not a file on a disk; it's built *for you*, per request. The moment a response is computed instead of read, you've crossed from "static site" into "backend" — and that's Layers 4 and beyond. For now: files.

---

## Two ways to open your own page

> **This week you'll write your first HTML file. You want to see it. What are your options?**

Say the file is `/home/myUser/web/hello.html`. Option one is the double-click — or, terminal habit, from the shell:

```
xdg-open ~/web/hello.html     # opens in your default browser
```

Look at the address bar: `file:///home/myUser/web/hello.html`. There's the **scheme** slot from the last lesson, filled with `file` — and the rest is an absolute path you can read fluently. This URL means: *no network, no request, no server — browser, just read this file off the local disk yourself.*

Option two is to do it the way the real web does: run a server on your machine and let the browser request the page over HTTP, exactly as it would from across the planet.

For a lone HTML file this week, both show the same pixels — and `file://` is fine for quick peeks. So why learn the second way at all?

> **Because `file://` is a dead end, and you'll hit the wall soon.**

Over `file://` there are no requests, no paths being resolved by a server, no headers, no status codes — none of the machinery the web actually runs on. Browsers also treat local files as second-class citizens: for security they quietly restrict what a `file://` page may do, and some things you'll meet soon simply won't work there. And nothing that needs a server — form submissions, anything generated — can ever work without one. The professional habit, from this unit onward, is: **develop against a real server, even locally.** So let's get you one.

---

## `localhost` and ports — an address for your own machine

Two small pieces first, then the payoff.

> **If client and server are both your laptop, what "host" goes in the URL?**

**`localhost`** — the reserved name from the last lesson that always resolves to `127.0.0.1`, meaning *this machine*. A request to `localhost` goes out the network stack and straight back in, never touching the wire. It's how developers everywhere talk to the servers running on their own machines, and you'll type it thousands of times from here on.

> **One machine can run many server processes at once — a web server, a database, two projects side by side. A request arrives at the machine... which process gets it?**

That's what a **port** is for: a number (0–65535) that a listening process claims, so the machine can sort arriving connections by number, like apartment numbers in one building at one street address. IP address gets you to the building; port gets you to the door. Protocols have customary defaults — HTTP is port 80, HTTPS is 443 — which is why you've never had to type one for a normal website: `http://example.com` silently means `http://example.com:80`. On your own machine, the low ports are reserved (permissions! — low ports belong to `root`), so development servers pick high ones: 8000, 3000, 5173. You name a port in a URL with a colon: `localhost:8000`.

---

## Run your first server

> **Enough theory. Can you actually be the other end of an HTTP conversation, right now?**

You can, with zero installation. Python ships with a tiny, serve-this-directory web server, perfect for development (and *only* development). Make a directory with something in it, stand inside, and start it:

```
mkdir -p ~/web && cd ~/web
echo "<h1>hello from my own server</h1>" > index.html
python3 -m http.server 8000
```

The terminal prints `Serving HTTP on 0.0.0.0 port 8000 ...` — and then *stops*. No prompt comes back. Layer 1 tells you exactly what's happening: this is a **foreground process**, alive and occupying your terminal, doing its wait-for-requests loop. It will sit there until you `Ctrl+C` it.

Now open a browser and visit:

```
http://localhost:8000
```

There's your page — delivered by a genuine HTTP request to a genuine server process that *you own*. (Why did it serve `index.html` when the path you requested was just `/`? Convention: when a request names a directory rather than a file, servers look for a file called `index.html` inside it. That's why homepages are called index pages — and why this training plan's tables of contents are `index.md` files.)

Now the part that ties the whole chapter together: **look back at the terminal.** For every visit, a line appeared:

```
127.0.0.1 - - [05/Jul/2026 14:02:11] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [05/Jul/2026 14:02:15] "GET /favicon.ico HTTP/1.1" 404 -
```

You are reading a live server log — the same kind that ends up in `/var/log` on real machines. Each line is one request: who asked (`127.0.0.1` — you), the method and path (`GET /`), and the status the server answered with. And look — a `404` you never asked for: the *browser* silently requested `/favicon.ico` (the little tab icon), your directory doesn't have one, the server said not-found. Two lessons of theory, confirmed in two log lines: requests are real, browsers make more of them than you think, and status codes report what happened to each.

For the full loop, open a **second terminal** (the first is occupied — a running process, remember) and be a client with `curl`:

```
curl -v http://localhost:8000/
curl -I http://localhost:8000/nothing-here.html    # earn yourself a 404 on purpose
```

Client, server, request, response, status, log — every actor in this chapter, all on one laptop, all under your control.

---

## The mental model to keep

> **A web server is a process that answers requests, and in the simplest case it answers them by reading files.** Client and server are roles, not machines. URL paths map onto filesystem paths under the server's root — a static site *is* a directory. `localhost` is your machine talking to itself; a port is the numbered door a listening process claims. And from now on, you develop the way the web works: files served over HTTP by a real (local) server — because `file://` skips the machinery you're here to learn.

Later, servers will *compute* answers instead of reading them — that's the backend story. The request/response contract stays identical.

---

## Exercises — show me

Do these and show me (live, or paste commands, output, and — where asked — what the browser showed).

1. **(Q1, Q2)** In your own words, two sentences max: what's a client, what's a server, and what *is* a web server in Layer 1 terms?
2. **(Q4)** Create `~/web/hello.html` containing `<h1>hello</h1>` and open it *without* a server. Show me the full URL in the address bar and read it to me: scheme, then path.
3. **(Q5, Q6)** Serve `~/web` with `python3 -m http.server 8000` and open `http://localhost:8000/hello.html` in the browser. Then read the URL to me: scheme, host, port, path — and tell me what each part meant in *this* case.
4. **(Q6)** With the server running, show me its log after a few browser visits. Point at one line and decode it: who asked, for what, with what result. Find the `favicon.ico` 404 and explain where that request came from — you never typed it.
5. **(Q3, Q6)** From a second terminal, `curl -I` a path that doesn't exist under `~/web` and show me the status. Then explain, in filesystem terms, *why* the server chose that code.
6. **(Q2)** While the server runs, find its process in `htop` (or with `ps`) and show it to me. Then stop the server with `Ctrl+C`, reload the browser tab, and describe what happens now — and why "the site is down" is often literally *this*.
7. **(Q3)** In one sentence each: what is a static site, and what will it mean for a server to *generate* a response instead? (No code — just the idea.)
