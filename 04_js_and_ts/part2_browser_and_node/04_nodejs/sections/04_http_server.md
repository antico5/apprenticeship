# A web server, by hand — the payoff of "a server is just a program"

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 4: JavaScript in Node · reading time ~20–35 min · run every example.*

This is the section the whole tower has been climbing toward. Back in Layer 3 you learned the sentence that demystifies the entire web: *a web server is just a program — a process in a loop that reads a request and returns a response.* You even ran one — Python's `http.server`, serving files from a directory, its log scrolling with every visit. But that server could only hand back files that already existed on disk.

Now you write the server yourself, in the language you know — and yours will do the thing that makes it a **backend**: *generate* responses that never existed as files at all.

---

## Questions you'll be able to answer

1. Layer 3 said a server is a program in a loop. What does that program look like in Node — how do you start listening?
2. A request arrives. How do you read what was asked — the method and the URL — and decide what to answer?
3. How do you set a status code and `Content-Type`, and send **JSON** back?
4. How do you route by hand — different URLs, different answers — and how does doing it by hand set up the framework that will take it over?

---

## `createServer` — the loop, written out

Node's built-in `http` module turns "a process that answers requests" into a handful of lines:

```
// server.mjs
import { createServer } from 'node:http'

const server = createServer((req, res) => {
  // this function runs ONCE PER REQUEST — it IS the loop Layer 3 described
  res.end('hello from my own node server\n')
})

server.listen(3000, () => {
  console.log('listening on http://localhost:3000')
})
```

Run `node server.mjs`. Just like the Python server in Layer 3, it *doesn't give your prompt back* — it's a foreground process (Layer 1) sitting in its wait-for-requests loop until you `Ctrl+C` it. The `(req, res) => {}` function is the heart of the thing: Node calls it for *every* incoming request, handing you two objects — `req`, everything about what was asked, and `res`, the response you're assembling. Layer 3 described this loop in words; here it is in code, and Node runs it for you.

Visit `http://localhost:3000` in a browser, or, from a second terminal:

```
curl http://localhost:3000/        // hello from my own node server
```

`localhost:3000` — your machine, on the port your process claimed (Layer 3's "numbered door"). You are now standing at *both* ends of the conversation.

## Reading the request: method and url

The two things you route on live right on `req`:

```
const server = createServer((req, res) => {
  console.log(req.method, req.url)   // e.g.  GET /api/time   — this is your live server log
  res.end('ok\n')
})
```

`req.method` is the HTTP verb — `GET`, `POST`, and the rest from Layer 3. `req.url` is the path (plus any `?query=string`) the client asked for. That `console.log` line *is* the server log you watched scroll in Layer 3 — except now you wrote it, and you decide what it says. Every request that arrives announces its method and path; that's your window onto what clients are doing.

## Sending JSON: status, Content-Type, body

A backend usually answers with **JSON**, not HTML. Three moves build a proper JSON response:

```
const data = { message: 'hello', time: Date.now() }

res.statusCode = 200                                // the status  (Layer 3: 200 = OK)
res.setHeader('Content-Type', 'application/json')   // tell the client these bytes are JSON
res.end(JSON.stringify(data))                       // the body — the object serialized to text
```

Each line is a Layer 3 concept made concrete. The **status code** is the one-number verdict (200 OK, 404 Not Found, 500 server error). The **`Content-Type` header** matters more than it looks: it's how the client knows the bytes are JSON and not HTML or plain text — set it wrong and `fetch`'s `res.json()` from Chapter 3 will choke on the other end. And the **body** must be a *string* (or bytes), so you `JSON.stringify` your object on the way out — the exact mirror of the `JSON.parse` that `fetch` did on the way in. Status, header, body: the response anatomy from Layer 3, now assembled by your own hand.

## Routing by hand

A real server answers different URLs differently. With nothing but `req.method`, `req.url`, and `if`, you route:

```
// server.mjs — a tiny JSON API, routed by hand
import { createServer } from 'node:http'

const server = createServer((req, res) => {
  res.setHeader('Content-Type', 'application/json')   // everything this server returns is JSON

  if (req.method === 'GET' && req.url === '/api/ping') {
    res.statusCode = 200
    res.end(JSON.stringify({ pong: true }))
    return
  }

  if (req.method === 'GET' && req.url === '/api/time') {
    res.statusCode = 200
    res.end(JSON.stringify({ now: new Date().toISOString() }))   // COMPUTED, fresh per request
    return
  }

  // nothing matched → 404, and say so in JSON
  res.statusCode = 404
  res.end(JSON.stringify({ error: 'not found', path: req.url }))
})

server.listen(3000, () => console.log('http://localhost:3000'))
```

Test the whole thing (the `-i` flag shows the status line and headers, not just the body):

```
curl -i http://localhost:3000/api/ping    // 200,  {"pong":true}
curl -i http://localhost:3000/api/time    // 200,  a fresh timestamp
curl -i http://localhost:3000/nope        // 404,  {"error":"not found","path":"/nope"}
```

Now look hard at `/api/time`. Hit it twice and the timestamp **changes** — because there is no `time.json` file being read; the response is *built on the spot*, for that one request, and then it's gone. That is the exact line Layer 3 drew: reading a file that already exists is a **static site**; *computing* the answer per request is a **backend**. Your bank's balance page, remember, isn't a file sitting on a disk — it's generated *for you*, per request. You just crossed that line. Everything beyond it — checking who's asking, querying a database, assembling an answer that lives for one moment — is this same move, scaled up.

## One catch: the URL isn't just the path

Try `curl 'http://localhost:3000/api/time?tz=utc'` against the router above and you'll get the **404**, not the time. Why? Because `req.url` is the *whole* thing after the host, query string included — `"/api/time?tz=utc"` — which does not `=== '/api/time'`. Matching the raw string breaks the instant a real client tacks on a `?query`. The honest fix is to parse it:

```
const url = new URL(req.url, 'http://localhost')   // parse the raw url into its parts
console.log(url.pathname)                 // '/api/time'   — the path, without the query
console.log(url.searchParams.get('tz'))   // 'utc'         — a query parameter, cleanly
```

`new URL(...)` (the very same `URL` you met alongside `fetch` in Chapter 3) splits the path from the query string for you, so you route on `url.pathname` and read parameters from `url.searchParams`. Add that to the growing list of things you're doing by hand — parsing the URL is one more chore a framework will quietly take over.

## Reading a request body (a POST)

`GET` requests *ask* for data; `POST` requests *send* it — a form submission, a new record. The body arrives the same way stdin did in section 2: as a **stream**, in chunks you accumulate:

```
if (req.method === 'POST' && req.url === '/api/echo') {
  let body = ''
  req.on('data', chunk => { body += chunk })   // chunks arrive over time...
  req.on('end', () => {                          // ...'end' fires when the body is complete
    const parsed = JSON.parse(body)              // the client sent JSON text; parse it to an object
    res.statusCode = 200
    res.end(JSON.stringify({ youSent: parsed }))
  })
  return
}
```

```
curl -X POST http://localhost:3000/api/echo -d '{"name":"Ana"}'
// {"youSent":{"name":"Ana"}}
```

Recognize the shape — `.on('data')` then `.on('end')` — it's the identical stream pattern you used to read stdin. A request body isn't handed to you whole; you gather it, piece by piece. (Production code would also guard against a body that never ends, or text that isn't valid JSON — but the mechanism is exactly this.)

## Feel the boilerplate — then meet the relief (Layer 5)

Step back and count what you did *by hand* in that small server:

- started the HTTP server and bound a port;
- checked `req.method` and `req.url` with `if` after `if` to route, and parsed the URL by hand to separate the path from the query;
- set `res.statusCode` on every single branch;
- set `Content-Type` yourself, every time;
- `JSON.stringify`'d every response and `JSON.parse`'d every request body;
- accumulated the POST body chunk by chunk.

It *works* — but now imagine twenty routes. The `if`-ladder sprawls, you set `Content-Type` in fifteen places, you re-parse bodies everywhere, and one forgotten `return` leaks two responses into a single request. **This is the pain.** Sit in it for a second, because it's the setup for the relief.

In **Layer 5, Next.js route handlers delete all of it.** You'll write a function in a file whose *path is the route* — `app/api/time/route.ts` — like this:

```
// Layer 5 preview — you do NOT write this yet
export async function GET() {
  return Response.json({ now: new Date().toISOString() })
}
```

No `createServer`, no `listen`, no `req.url` `if`-ladder (the file's *location* is the URL). No manual `Content-Type` (`Response.json` sets it for you). No hand-written `stringify`. No chunk-accumulating for the body (`await req.json()` does it in one line). Next does the `createServer`, the routing, the headers, and the parsing — every single thing you just did by hand. But you will never once wonder what it's *doing under there*, because you built the raw version first. That's the whole method of this training, stated in Layer 4's own arc: the framework arrives as **relief, not magic**. You earned the relief in this section — by paying for it once, here.

---

## The mental model to keep

> **An HTTP server is the Layer 3 promise made literal: a Node process running one function per request, reading `req` (method + url) and writing `res` (status + `Content-Type` + body). Reading a file was a *static site*; *computing* the response is a *backend* — and hitting `/api/time` twice, getting two different answers, is you standing on that exact line. Everything you wired by hand — the routing, the status codes, the JSON, the body-gathering — is precisely what Next's route handlers take over in Layer 5. You'll accept that gift knowing exactly what it costs, because you paid it once, right here.**

---

## Exercises — show me

Run the server with `node`; test it with `curl` (and, for one, `fetch`). Each maps to a question above.

1. **(Q1, Q3)** Write a server that answers *every* request with status 200 and the JSON body `{ message: 'hello' }`. Run it, then `curl -i http://localhost:3000/` and show me the status line and the `Content-Type` header coming back as `application/json`.
2. **(Q2, Q4)** Add routing: `GET /api/ping` → `{ pong: true }`; `GET /api/time` → `{ now: <timestamp> }`; anything else → `404` with `{ error: 'not found' }`. `curl -i` all three and show me the three different status codes.
3. **(Q3)** From the browser console (or a second `.mjs` script), run `fetch('http://localhost:3000/api/time').then(r => r.json())`. Do it twice and show that the timestamp changed. In one sentence: why does that prove the response was *generated*, not read from a file?
4. **(Q4)** In your own words: name three things you wired by hand in this server that Next's route handlers will do for you in Layer 5 — and, for each, one sentence on the pain it removes.
