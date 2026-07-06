# What happens when you type a URL — the whole journey, demystified

*Part of Layer 3 — The Web's Materials · Chapter 1: The Web & the Browser · reading time ~30–45 min · keep a terminal and browser open.*

You've done it thousands of times: type `google.com`, press Enter, page appears. It feels instant and it feels like magic — and "magic" is exactly the word we've been training out of you since Layer 1. A shell command isn't magic (it's a file found via `PATH` and run as a process), and neither is this. Between your Enter key and the pixels on screen there is a short, concrete, *knowable* chain of events — and once you can narrate it, the entire web stops being a black box. Every bug you'll ever debug in a browser lives somewhere on this chain, so let's walk it end to end.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the parts of a URL — what do the scheme, host, path, query, and fragment each do?
2. When you type a name like `example.com`, how does your machine find *which computer on the internet* to talk to?
3. What actually travels across the wire when a page loads — and in what format?
4. What does an HTTP **request** look like, piece by piece? What does a **response** look like?
5. What are status codes, what do the families (2xx/3xx/4xx/5xx) mean, and which famous ones should you recognize on sight?
6. How can you make an HTTP request *yourself*, from the terminal, and read the raw answer with your own eyes?

---

## Anatomy of a URL

> **You type `https://example.com/products/shoes?color=red#reviews`. That string is dense with instructions. What is each piece telling the machine to do?**

A URL isn't one thing — it's an address made of parts, each with a job:

```
https://example.com/products/shoes?color=red#reviews
└─┬──┘  └────┬────┘└──────┬──────┘└────┬───┘└───┬───┘
scheme     host          path        query   fragment
```

- **Scheme** (`https`) — *which protocol to speak*. A protocol is just an agreed format for a conversation. `http` is the web's protocol; `https` is the same conversation, encrypted. You've already met another scheme without realizing it: `file://` (you'll use it in the next lesson).
- **Host** (`example.com`) — *which computer to talk to*. This is a name for a machine somewhere on the internet. More on how names become machines in a moment.
- **Path** (`/products/shoes`) — *what to ask that computer for*. Look at it. It's a **path** — same word, same slashes, same idea as Layer 1. That's not a coincidence, and the next lesson makes the connection literal: on many servers this path maps straight onto a directory tree.
- **Query** (`?color=red`) — *extra parameters*, as `key=value` pairs (multiple ones joined with `&`). Like arguments to a command: same program, tweaked behavior.
- **Fragment** (`#reviews`) — *a spot inside the page*. This part never even gets sent to the server; the browser keeps it and scrolls to that section after the page loads.

Read a few real URLs from your own browsing with this decoder and they'll all snap into focus. The two pieces that do the heavy lifting — and the ones this lesson is really about — are **host** (who to ask) and **path** (what to ask for).

---

## DNS — the phonebook

> **`example.com` is a name humans invented. Computers on a network find each other by IP address — numbers like `93.184.215.14`. Who translates?**

You saw IP addresses in your networking classes: every machine reachable on the internet has one, and packets are routed by number, not by name. Nobody wants to type numbers, so the internet runs a giant distributed phonebook called **DNS** (Domain Name System). Before your browser can talk to `example.com`, it asks DNS: *"what's the number for this name?"* — and gets back an IP address.

You can do the lookup yourself:

```
dig example.com +short     # or: nslookup example.com
```

(If `dig` isn't installed, you know what to do — Layer 1 taught you the package manager. It lives in the `dnsutils` package on Ubuntu.)

Out comes an IP address. That's the whole trick: **DNS turns a name into a number, and everything after that happens by number.** When a site is "down" but only for some people, or a domain was just moved and half the world sees the old server — that's DNS. It's a lookup step, it happens before anything else, and it can fail or lag independently of the actual website.

One name from the phonebook to file away now, because it appears in the next lesson: `localhost` is a special hostname that always means *this machine right here* — the IP `127.0.0.1`. Your computer can be both the asker and the answerer.

---

## The other end of the line is just a computer

> **So your browser has a number. Who's listening at that number?**

A computer. A completely ordinary computer — and here's the satisfying part: **overwhelmingly, it's running Linux.** The machine serving you a webpage from the other side of the planet has a filesystem with `/home` and `/var/log`, it runs processes you could see with `htop`, it has users and permissions — everything from Layer 1 applies to it. "Server" sounds grand, but it names a *role*, not a species: a computer whose job is to sit there, listen, and answer requests. When you eventually SSH into one for a client project, it will feel like home, because it is the home you already learned.

Your browser opens a connection to that machine (over TCP — you covered the plumbing academically, and that level of detail is fine here; the packets get where they're going and arrive in order, that's all we need). Then the interesting part begins: the two computers *talk*. In what language?

---

## HTTP is text — you can read it

> **What actually travels over that connection? Binary gibberish only machines understand?**

No — and this is the revelation of the lesson: **HTTP is plain text.** Human-readable, line-by-line text, the same stuff you've been `cat`-ing and editing since Layer 1. A browser asking for a page sends something you can read aloud:

```
GET /products/shoes HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 ...
Accept: text/html
```

Piece by piece:

- **Method** (`GET`) — the *verb*: what kind of action this is. `GET` means "give me this thing." There are others — `POST` means "here, take this data" (you'll send your first one in the Forms chapter) — but `GET` is what every page load and every click on a link uses.
- **Path** (`/products/shoes`) — straight out of the URL you just dissected.
- **Headers** (`Host:`, `Accept:`, ...) — metadata as `Name: value` lines. Notes about the request: who's asking, what formats they'll accept, what language they prefer. You don't memorize headers; you learn the handful that matter as they matter.

And the server answers in the same plain-text style:

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256

<!doctype html>
<html>
...
```

- A **status line** — a numeric verdict on how it went (next section).
- **Headers** again — this time notes about the answer: what kind of content this is (`Content-Type`), how big, whether to cache it.
- A blank line, then the **body** — the actual goods. For a page, the body is HTML: *text*. The web's payload is text describing the page, and the browser's whole job (two lessons from now) is turning that text into pixels.

Hold onto the shape, because it is the single most load-bearing mental model of this entire unit and the backend layers after it:

**Request: method + path + headers. Response: status + headers + body.** Every page load, every image, every API call your future React apps make — all of them are exactly this, nothing more.

---

## Status codes — the server's one-number verdict

> **The server answered. Did it *work*? How does the browser — or you, debugging at 6pm — know at a glance?**

The first thing in every response is a three-digit **status code**, and the first digit sorts them into families:

| Family | Meaning | The gist |
|---|---|---|
| **2xx** | Success | "Here you go." |
| **3xx** | Redirect | "Not here — go ask over there instead." |
| **4xx** | Client error | "*You* messed up — bad request, no such thing, not allowed." |
| **5xx** | Server error | "*I* messed up — something broke on my end." |

The 4xx/5xx split is the one to internalize: it assigns *blame*. 4xx means the asker got it wrong; 5xx means the answerer fell over. When a client says "the site is broken," your first question will be: what status code? — because it tells you which side of the wire to start debugging.

Four codes are famous enough that you'll recognize them like old friends:

- **200 OK** — worked, here's your content.
- **301 Moved Permanently** — this URL now lives elsewhere; the response's `Location:` header says where, and the browser follows it automatically.
- **404 Not Found** — the path you asked for doesn't exist on this server. You've seen this one your whole life; now you know precisely what it means: *host answered fine, path came up empty.*
- **500 Internal Server Error** — the server's code crashed while producing the answer. When you write backends later, your bugs will wear this number.

---

## See it yourself: `curl`

> **All that structure is supposedly flying around every time you load a page. Can you catch one in the open and look at it?**

Yes — from the terminal, with a tool you may have already brushed against in Layer 1: `curl`. It does what a browser does — sends an HTTP request, receives the response — but *renders nothing*. It just hands you the raw text, which is exactly what we want.

```
curl https://example.com
```

Out pours HTML — angle brackets, tags, readable text in between. **That is a webpage.** Not a picture of one, not some compiled artifact: the actual thing servers send and browsers receive is this text, and by the end of the unit you'll be writing it by hand.

Now look behind the curtain with `-v` (verbose):

```
curl -v https://example.com
```

`curl` shows the conversation: lines starting with `>` are what it *sent* — there's your `GET / HTTP/1.1`, there are the headers — and lines starting with `<` are what came *back* — there's `HTTP/1.1 200 OK`, the response headers, then the body. Everything this lesson described, live on your screen.

Two more flags for your toolkit:

```
curl -I https://example.com          # -I: headers only, skip the body
curl -I http://google.com            # watch a redirect happen: 301 + a Location: header
```

That second one is worth savoring: Google answers `301`, tells you the real address in `Location:`, and a browser would silently follow it. `curl` shows you the machinery browsers hide.

---

## The mental model to keep

> **The web is computers sending each other structured plain text.** A URL names a machine (host, found via DNS) and a thing on it (path). Your browser sends a text request — *method, path, headers* — and the server, an ordinary Linux computer, sends back a text response — *status, headers, body*. The body of a page is HTML: text. Everything else in this unit is about what's *in* that text; everything in the backend layers is about how servers *produce* it.

No magic anywhere on the chain. Just a phonebook, a connection, and two computers exchanging text you can read.

---

## Exercises — show me

Do these in the terminal and show me the results (live, or paste commands and output). If you can narrate what you're seeing, this rung is yours.

1. **(Q1)** Take this URL and label every part (scheme, host, path, query, fragment), then tell me which part never gets sent to the server: `https://shop.example.com/search/results?q=boots&size=42#top`
2. **(Q2)** Use `dig` (or `nslookup`) to look up the IP address of two sites you use daily. Then explain in one sentence what just happened and *when* in a page load it would normally happen.
3. **(Q3, Q6)** `curl https://example.com` and show me the output. Point at it and tell me: what is this text, and what will the browser do with it?
4. **(Q4)** Run `curl -v https://example.com` and walk me through the conversation: show me the request method and path, one request header, the status line, one response header, and where the body starts.
5. **(Q5)** Run `curl -I http://google.com` and explain the status code you get and what the `Location:` header is telling you. Then find me a real `404`: request a path that doesn't exist (e.g. `curl -I https://example.com/no-such-page`) and show me the verdict.
6. **(Q5)** Without looking: tell me the four status families and who's "at fault" in each, plus the four famous codes and what each means.
