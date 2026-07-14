# Milestone 1 — the API

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 7: Build — Capstone · working time varies · this is a build, not a read.*

Build the server first, because the server defines the contract the client will consume. By the end of this milestone you'll have a running Node process that answers four HTTP endpoints in JSON, backed by an in-memory store, routed entirely by hand — and the shared types the whole app hangs from. No client yet; you'll drive it with `curl` and prove it works before a single line of browser code exists.

---

## Questions you'll be able to answer

What you'll **prove you can do** here:

1. Can you route HTTP requests by hand — match a method and a path, dispatch to the right handler, and answer the misses (`404`, `405`) as deliberately as the hits?
2. Can you read a request body off a Node stream, turn callbacks into a Promise, and hand back `unknown` — not `any` — at the door?
3. Can you return JSON with honest status codes, and wrap the whole server so a bad request is a clean `4xx` instead of a crash?
4. Can you write the type once, in one file, so it's ready for the client to import unchanged?

---

## Set up the skeleton

Three folders and a compiler. Make `shared/`, `server/`, `client/`, then a `package.json` with `"type": "module"` and a `tsconfig.json` in `strict` mode. The scripts you'll want:

```json
{
  "type": "module",
  "scripts": {
    "build": "tsc && cp client/index.html client/styles.css dist/client/",
    "start": "node dist/server/index.js",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "format": "prettier --write ."
  }
}
```

The `tsconfig.json`, minimal but strict:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "lib": ["ES2022", "DOM"],
    "outDir": "dist",
    "rootDir": ".",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noEmitOnError": true,
    "skipLibCheck": true
  },
  "include": ["shared", "server", "client"]
}
```

`build` compiles all three folders into `dist/` and copies the static files next to the compiled client, so `dist/client/` is a self-contained web root. `start` runs the compiled server on plain Node — no `tsx`, no loader, because you want to be able to open `dist/server/index.js` and *see the types gone*: that's ["types are erased at build"](../../01_why_typescript/index.md) made visible.

> **The NodeNext gotcha, once:** with `module: "NodeNext"`, relative imports in your source must carry a `.js` extension — you import the *output* filename, even though the file on disk is `.ts`. So `server/store.ts` imports `"./store.js"`, not `"./store"`. It feels wrong the first time; it's correct, it's the modern Node ESM rule, and you'll meet it again in Layer 5. Name it and move on.

## The shared types — the contract

This is the most important file in the project. It lives in `shared/` and *both* other folders import it.

```typescript
// shared/types.ts

// One task. The server owns id and createdAt — the client never invents them.
export interface Task {
  readonly id: string;
  title: string;
  done: boolean;
  readonly createdAt: number; // epoch milliseconds
}

// The body the client sends to create a task. No id, no createdAt, no done.
export interface NewTask {
  title: string;
}

// Every response the API returns is one of these two shapes.
// A discriminated union: check `ok`, and the type narrows to the right half.
export type ApiResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: string };
```

Three decisions worth defending in review. `readonly id` and `readonly createdAt` say *these never change after creation* — a fact the compiler will now enforce (from [ch. 3](../../03_interfaces_unions_literals/index.md)). `NewTask` is a **separate, smaller** type, not `Task` with optional fields — the create-body genuinely has a different shape than a stored task, and modeling it honestly means the server can't accidentally trust a client-supplied `id`. And `ApiResult<T>` is a **generic discriminated union** ([ch. 4](../../04_narrowing_and_discriminated_unions/index.md) + [ch. 5](../../05_generics_and_utility_types/index.md)): one envelope for every endpoint, where reading `.data` is impossible until you've checked `.ok`. That last one is the shape the client will lean on hardest.

## The store — an array in memory

```typescript
// server/store.ts
import type { NewTask, Task } from "../shared/types.js";

const tasks: Task[] = []; // the entire database. Restart = empty.
let nextId = 1;

export function listTasks(): Task[] {
  return tasks;
}

export function createTask(input: NewTask): Task {
  const task: Task = {
    id: String(nextId++),
    title: input.title,
    done: false,
    createdAt: Date.now(),
  };
  tasks.push(task);
  return task;
}

export function toggleTask(id: string): Task | undefined {
  const task = tasks.find((t) => t.id === id);
  if (task === undefined) return undefined;
  task.done = !task.done; // mutating the object the array holds — by reference
  return task;
}

export function deleteTask(id: string): boolean {
  const index = tasks.findIndex((t) => t.id === id);
  if (index === -1) return false;
  tasks.splice(index, 1);
  return true;
}
```

`toggleTask` is a small [references-vs-values](../../../part1_the_language/05_objects/index.md) exam: `.find()` hands you a *reference* into the array, so flipping `task.done` mutates the stored object in place — no need to write it back. Be ready to explain in review who else sees that change and why. Notice too that `toggleTask` returns `Task | undefined` and `deleteTask` returns `boolean`: the store reports "not found" in its return type rather than throwing, so the routing layer above can turn a miss into a clean `404`.

## The server — routing by hand

Now the piece with no framework under it. A request comes in; you read the method and the path off it and decide, yourself, where it goes.

```typescript
// server/index.ts
import { createServer, type IncomingMessage, type ServerResponse } from "node:http";
import type { ApiResult, Task } from "../shared/types.js";
import { listTasks, createTask, toggleTask, deleteTask } from "./store.js";
// plus a NewTask guard and the static-file server — shown below and next milestone

const PORT = 8787;

const server = createServer(async (req, res) => {
  try {
    const method = req.method ?? "GET";
    const url = new URL(req.url ?? "/", `http://localhost:${PORT}`);
    const path = url.pathname;

    if (path === "/api/tasks" && method === "GET") {
      return sendJson<Task[]>(res, 200, { ok: true, data: listTasks() });
    }

    if (path === "/api/tasks" && method === "POST") {
      const body = await readJson(req); // : unknown
      if (!isNewTask(body)) {
        return sendJson(res, 400, { ok: false, error: "Body must be { title: string }" });
      }
      return sendJson<Task>(res, 201, { ok: true, data: createTask(body) });
    }

    const toggle = path.match(/^\/api\/tasks\/([^/]+)\/toggle$/);
    if (toggle && method === "POST") {
      const task = toggleTask(toggle[1]);
      if (task === undefined) {
        return sendJson(res, 404, { ok: false, error: `No task ${toggle[1]}` });
      }
      return sendJson<Task>(res, 200, { ok: true, data: task });
    }

    const one = path.match(/^\/api\/tasks\/([^/]+)$/);
    if (one && method === "DELETE") {
      if (!deleteTask(one[1])) {
        return sendJson(res, 404, { ok: false, error: `No task ${one[1]}` });
      }
      return sendJson<null>(res, 200, { ok: true, data: null });
    }

    // Not an API route → try to serve a client file (built next milestone).
    if (method === "GET") return serveStatic(path, res);

    return sendJson(res, 405, { ok: false, error: `${method} ${path} not allowed` });
  } catch (err) {
    const message = err instanceof Error ? err.message : "Unknown error";
    sendJson(res, 500, { ok: false, error: message });
  }
});

server.listen(PORT, () => console.log(`http://localhost:${PORT}`));
```

Read the shape, not just the lines. Each endpoint is a guard — *is the path this, and the method that?* — that either answers and returns or falls through to the next. The regex captures the `:id` segment (`[^/]+` = "one or more non-slash characters"). A path that matches but with the wrong method falls all the way through to the deliberate `405`; a path that matches nothing GET-able 404s inside `serveStatic`. And the entire dispatch sits inside one `try/catch`: this is the [Part 1 error handling](../../../part1_the_language/08_async_and_errors/index.md) discipline as a *safety net for the process* — if anything below throws, the client gets a `500` and the server keeps running. A hand-rolled server with no outer catch is one malformed request away from dying.

## Reading the body — callbacks into a Promise, into `unknown`

A Node request is a stream; the body arrives in chunks over `"data"` events and finishes on `"end"`. That's the raw [Node callback](../../../part2_browser_and_node/04_nodejs/index.md) shape — and you wrap it in a Promise so the routing code above can just `await` it:

```typescript
function readBody(req: IncomingMessage): Promise<string> {
  return new Promise((resolve, reject) => {
    let raw = "";
    req.on("data", (chunk) => (raw += chunk));
    req.on("end", () => resolve(raw));
    req.on("error", reject);
  });
}

async function readJson(req: IncomingMessage): Promise<unknown> {
  const raw = await readBody(req);
  return JSON.parse(raw) as unknown; // JSON.parse returns `any` — cage it as unknown
}
```

Two things to defend. `readBody` is exactly the [callbacks → Promise](../../../part1_the_language/08_async_and_errors/index.md) conversion from Part 1, made real: events resolve or reject a Promise so the caller writes `await readBody(req)` instead of nesting callbacks. And `readJson` returns **`unknown`, not `any`** — `JSON.parse` is typed `any` by the standard library, the one `any` you can't delete, so you pin it to `unknown` on the very next expression. Now nothing downstream can touch it until it's checked. That check is `isNewTask`, a [type guard](../../04_narrowing_and_discriminated_unions/index.md):

```typescript
function isNewTask(value: unknown): value is NewTask {
  return (
    typeof value === "object" &&
    value !== null &&
    "title" in value &&
    typeof value.title === "string" &&
    value.title.trim().length > 0
  );
}
```

This is the whole reason a garbage body becomes a clean `400` instead of a broken task. You'll harden and generalize this in [Milestone 3](./04_milestone_3_types_and_validation.md); for now, one honest guard at the one place data enters.

## Sending JSON

One helper, so every response is shaped identically and typed against the shared envelope:

```typescript
function sendJson<T>(res: ServerResponse, status: number, body: ApiResult<T>): void {
  const payload = JSON.stringify(body);
  res.writeHead(status, {
    "Content-Type": "application/json",
    "Content-Length": Buffer.byteLength(payload),
  });
  res.end(payload);
}
```

Because `body` is typed `ApiResult<T>`, you *cannot* send a response that isn't the agreed envelope — the compiler won't let you forget the `ok` field or misspell `error`. The status code and the `ok` flag carry the same signal on two channels: the number is for HTTP-aware tools (`curl`, the browser, a proxy), the `ok` is for the typed client that's about to parse this. Both true at once, on purpose.

---

## The gate

Milestone 1 is done when the server builds clean (`npm run build`, zero errors) and **all four endpoints answer correctly to `curl`** — the right JSON, the right status code, including the error cases. Prove it below before you write any client. A server you haven't driven is a server you haven't built.

## The mental model to keep

> **A server is a function from a request to a response — and routing is just the branching inside it.** There is no magic under `http.createServer`: a request arrives as plain data (a method, a URL, headers, a body of `unknown`), and your whole job is to read that data, decide what it means, and write bytes back. Express and Next route handlers are this exact function with the branching pre-organized and the JSON helpers pre-written — nothing more. You built the smallest honest version by hand: method-and-path in, typed-JSON-and-status out, wrapped in one `try/catch` so a hostile request can answer with a `4xx` instead of killing the process. When the framework arrives, you'll recognize the machine, because this is it.

## Exercises — show me

Run `npm run build && npm start`, then drive it from another terminal. Show your mentor the output of each.

1. **List (empty), then create.** `curl -i localhost:8787/api/tasks` → `200` and `{"ok":true,"data":[]}`. Then `curl -i -X POST localhost:8787/api/tasks -H 'Content-Type: application/json' -d '{"title":"first"}'` → `201` and a task with a server-assigned `id`, `done:false`, and a `createdAt`. *(Proves: routing, the store, `201`, JSON out.)*
2. **List again.** `curl localhost:8787/api/tasks` → the task you just made is in the array. *(Proves: the in-memory store persists across requests within one run.)*
3. **Toggle, then toggle back.** `curl -i -X POST localhost:8787/api/tasks/1/toggle` → `200`, `done:true`; do it again → `done:false`. *(Proves: `:id` routing, reference mutation in the store.)*
4. **Delete, then confirm gone.** `curl -i -X DELETE localhost:8787/api/tasks/1` → `200`; list again → empty. *(Proves: delete + the store's `findIndex`/`splice`.)*
5. **The error cases — the real test.** Show all four: a bad create body `curl -i -X POST localhost:8787/api/tasks -d '{}'` → `400`; an unknown id `curl -i -X POST localhost:8787/api/tasks/999/toggle` → `404`; a wrong method `curl -i -X PUT localhost:8787/api/tasks` → `405`; and — the one that matters most — send *invalid JSON* `curl -i -X POST localhost:8787/api/tasks -d 'not json'` and show that the server answers (a `4xx`/`500`) **and is still running afterward.** *(Proves: the guard, deliberate misses, and the outer `try/catch` that keeps the process alive.)*
6. **Watch the types vanish.** Open `server/index.ts` and `dist/server/index.js` side by side. Point at three things present in the source and gone from the output. *(Proves you understand what `strict` bought you and what it cost at runtime: nothing.)*

Next: [Milestone 2](./03_milestone_2_the_client.md) — the browser client that consumes this API, and the manual state-to-DOM sync that will make you want React.
