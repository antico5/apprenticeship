# Chapter 1 — The Web & the Browser

Part of [Layer 3 — The Web's Materials](../index.md). Before writing a single tag, you learn what the web *is*: what actually happens between typing a URL and seeing a page, who talks to whom, what travels over the wire, and what the browser does with it. Everything here is built on Layer 1 ground — paths, processes, `curl`, the terminal — and everything after depends on it: by the chapter's end you'll have fetched raw HTML by hand, run your own web server, and opened the instrument panel (DevTools) you'll keep open for the rest of the unit.

## Sections

1. [What happens when you type a URL](./sections/01_what_happens_when_you_type_a_url.md) — URL anatomy, DNS as the phonebook, and HTTP as readable text: request (method, path, headers) and response (status, headers, body), verified live with `curl`.
2. [Clients, servers, and files](./sections/02_clients_servers_and_files.md) — a web server is just a process reading files from a filesystem; `localhost` and ports; `file://` vs serving; you run your first server with `python3 -m http.server` and watch its log.
3. [The three languages of the web](./sections/03_three_languages_of_the_web.md) — HTML (structure), CSS (presentation), JavaScript (behavior — named, taught next layer); why three languages and not one, and what separation of concerns buys you.
4. [The browser as a rendering machine](./sections/04_the_browser_as_rendering_machine.md) — the pipeline from text to pixels: parse → DOM tree → fetch resources → style → layout → paint; the forgiving parser, and why your source file and the DOM aren't the same thing.
5. [DevTools — first contact](./sections/05_devtools_first_contact.md) — the microscope for this whole unit: inspect the live DOM in Elements, watch every request in Network, and install the habit — *inspect first, then ask*.
6. [Reading the docs: MDN, caniuse, and Baseline](./sections/06_reading_the_docs.md) — browsers ship features on their own schedules, so every feature has a support story: MDN as the web's `man` pages (compat table at the bottom), caniuse for the quick check, Baseline badges for the one-word verdict — and the habit of checking before you adopt.
