*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 2: Events & interactivity · reading time ~30–40 min · build every example in a real page.*

# State by hand — the pain that names React

Look back at the four components you just built. Strip away what makes them different and the same skeleton is standing underneath all of them: a little piece of state — `isOpen`, the active tab index, which section is expanded — and code that, on every change, reaches into the DOM and makes it match. For one open/closed flag that's a pleasant one-liner. This leaf scales it up until it stops being pleasant.

That's not a warning to avoid — it's the destination. This whole tower was built on one principle: *feel the pain before you're handed the abstraction that removes it.* You wired routing by hand so Next would feel like relief; you hand-wrote the DOM so React would. This is the leaf where that pain gets a name and a face. We're going to keep a `state` object as the truth, sync the DOM to it by hand, and then push it far enough that the by-hand part visibly buckles. When it does — when you *feel* the specific way it buckles — you'll understand what React is for more deeply than any tutorial could tell you. Then you'll go build it in Layer 5 as a reward.

---

## Questions you'll be able to answer

Read with these in mind. By the end you should be able to answer each one in your own words — and in the exercises, prove it, including the bugs, in a served page.

1. What does it mean to keep a `state` object as the single source of truth?
2. What is the discipline **UI = f(state)**, and why does keeping it by hand hurt?
3. Where *exactly* does manual DOM-syncing break down — which bugs, and why?
4. What is the one problem all of this points at, and what will solve it?

---

## State as the single source of truth

> **In leaf 4, "the state" was scattered — a class here, an `aria-expanded` there, `hidden` on a panel. What if we stopped reading state *out of* the DOM and instead held it in one plain JavaScript value that the DOM merely *reflects*?**

That inversion is the whole idea, and it's worth stating sharply: **the state is the truth; the DOM is just a picture of it.** You don't ask the DOM "is this open?" by checking a class — the class is a *consequence*. The truth lives in one JavaScript object you own, and every visible thing is derived from it. Start with the smallest possible example so the pattern is unmissable — a counter:

```js
let state = { count: 0 };                       // the truth

const countEl = document.querySelector('#count');
const incBtn = document.querySelector('#inc');
const decBtn = document.querySelector('#dec');

function render() {
  countEl.textContent = state.count;            // UI = f(state): the DOM made to match the truth
}

incBtn.addEventListener('click', () => { state.count += 1; render(); });
decBtn.addEventListener('click', () => { state.count -= 1; render(); });

render();                                        // first paint — draw the initial state
```

Read the rhythm, because it's the heartbeat of this whole approach: **an event changes the state, then `render()` makes the DOM match.** Never touch `countEl.textContent` directly from a handler; only ever change `state` and call `render()`. The handlers don't know *how* to draw a count — they just mutate the truth and ask for a repaint. `render()` is `f`: give it the current state, it produces the correct UI. For a counter this is almost suspiciously clean. There's one piece of state and one place it shows, so "remember to re-render" is a rule you can't forget. Now let's add pieces until you can.

---

## UI = f(state) — the discipline, drawn out

> **A counter has one number in one place. A todo list has many items, each with its own done-flag, plus a filter that hides some of them, and things get added and deleted while the page runs. Can the same "change state, then render" rhythm hold?**

It can — that's the point of the discipline — but watch how much more `render` has to do. The state is now an array plus a filter; `render` has to rebuild the entire list from it every time:

```js
let state = {
  todos: [],                 // each: { id, text, done }
  filter: 'all',             // 'all' | 'active' | 'done'
};
let nextId = 1;

const form = document.querySelector('#todo-form');
const input = document.querySelector('#new-todo');
const listEl = document.querySelector('#todos');

function visibleTodos() {                          // derive the shown subset from state
  if (state.filter === 'active') return state.todos.filter((t) => !t.done);
  if (state.filter === 'done')   return state.todos.filter((t) => t.done);
  return state.todos;
}

function render() {
  listEl.innerHTML = '';                           // wipe the whole list…
  for (const todo of visibleTodos()) {             // …and rebuild it from state, every time
    const li = document.createElement('li');
    li.dataset.id = todo.id;
    li.classList.toggle('done', todo.done);

    const check = document.createElement('input');
    check.type = 'checkbox';
    check.checked = todo.done;

    const label = document.createElement('span');
    label.textContent = todo.text;                 // textContent, not innerHTML — you're now responsible for safety too

    const del = document.createElement('button');
    del.textContent = 'delete';
    del.className = 'delete';

    li.append(check, label, del);
    listEl.append(li);
  }
}
```

And the handlers, each one the same rhythm — mutate the truth, then `render()`:

```js
form.addEventListener('submit', (event) => {
  event.preventDefault();                          // leaf 3
  const text = input.value.trim();
  if (!text) return;
  state.todos.push({ id: nextId++, text, done: false });
  input.value = '';
  render();                                         // ← forget this line and the screen lies
});

listEl.addEventListener('change', (event) => {      // delegation (leaf 2)
  if (!event.target.matches('input[type="checkbox"]')) return;
  const id = Number(event.target.closest('li').dataset.id);
  const todo = state.todos.find((t) => t.id === id);
  todo.done = event.target.checked;
  render();
});

listEl.addEventListener('click', (event) => {       // delegation again
  if (!event.target.matches('.delete')) return;
  const id = Number(event.target.closest('li').dataset.id);
  state.todos = state.todos.filter((t) => t.id !== id);
  render();
});

render();                                            // first paint
```

Everything you've learned in this chapter is in that code — delegation, `preventDefault`, `classList`, array methods from Part 1 — and it *works*. Add, check, delete, filter; the list is always a faithful picture of `state.todos`. `UI = f(state)`, held together by your own hand. Now let's name what that hand-holding costs, because the costs are not hypothetical — they're already lurking in the code above.

---

## Where it buckles — naming the pain precisely

> **The todo works. So what's wrong? Nothing is *broken* — the trouble is everything that has to stay true, that only stays true because *you keep remembering to make it true*.**

Four specific pains. Feel each one; don't just read it.

**1. The DOM only matches the truth because you *remembered* to say so.** Every handler ends in `render()`. That line is load-bearing and invisible — delete it from the submit handler and the todo is added to `state.todos` but never appears on screen. No error, no crash. The state is right; the picture is a lie. Now imagine ten handlers instead of three, edited over months by different people. *"Did every path that changes state also re-render?"* becomes a question you can never stop asking, and the day someone answers it wrong, the bug is a screen that silently disagrees with reality. Your correctness rides entirely on human memory.

**2. Re-rendering blows away everything the browser was holding.** `render()` does `listEl.innerHTML = ''` and rebuilds every row from scratch — *brand-new elements each time*. So anything the browser was tracking on the old elements is destroyed: focus, text selection, a checkbox mid-animation, scroll position inside the list. Start typing in an in-list field and let a render fire — your cursor is gone, because the input you were typing in no longer exists; a fresh clone stands in its place. The fix people reach for is worse than the disease: stop rebuilding everything and instead *surgically* update only what changed — "this one checkbox flipped, so touch only its `<li>`." That's faster and preserves focus, but now you're hand-writing DOM-diffing logic, by hand, in every handler, and *that* code is where the truly nasty bugs breed.

**3. It doesn't compose.** Add a counter — "3 items left" — that also depends on `state.todos`. Now *two* things must update on every change, and you must remember *both*, everywhere. Add a fourth. Now picture a real app: dozens of pieces of state, each surfacing in several places, and a mental matrix of "when X changes, these six spots must re-sync." You maintain that matrix in your head, and every new feature enlarges it. This is the cost that grows *fastest* — not linearly with your app, but with the app's connections.

**4. Everything tangles.** Look again at the submit handler: it reads an input, validates, mutates state, clears a field, *and* triggers rendering — event-handling, business logic, and view-updating knotted into one function. Across a whole app, "where does the UI get updated?" has no answer, because the answer is *everywhere, a little, mixed into everything else.*

None of these is a mistake you made. They are inherent to the approach — *manually keeping a picture in sync with a truth.* You did it correctly and the costs showed up anyway. That is the tell of a missing abstraction.

---

## The one problem — and its name

> **Step back from the four pains and ask what single wish would erase all of them at once. What would you have to stop doing by hand?**

Here it is, and it's worth reading slowly. In every version above you wrote `render` — a function that, given the current state, produces the correct UI. That function is the *good* part; it's the honest description of what your interface *is*. The misery is everything around it: **remembering to call it, calling it without destroying focus and scroll, calling it in every one of the many places state changes, and keeping it untangled from your logic.**

So the wish is exact: **you want to write `UI = f(state)` once — just describe what the DOM should look like for any given state — and have *something else* take responsibility for running it, efficiently, every time state changes, touching only what actually differs, so you never hand-sync, never forget a `render()`, and never blow away focus.**

That something else is **React.**

That is what React *is* — not a mysterious framework, but the machine that takes over the by-hand part you just felt buckle. You write a function of state that describes the UI; React calls it when state changes, compares the result to what's on screen (a "virtual DOM" diff — the surgical update from pain #2, done for you, correctly), and touches only the elements that changed. Pain #1 (forgetting to re-render) vanishes: you never call render, React does. Pain #2 (blown-away focus) vanishes: React updates in place instead of wiping. Pain #3 (doesn't compose) vanishes: every piece of UI is a function of state, so they all re-derive automatically together. Pain #4 (tangle) vanishes: description of the view lives apart from the logic that changes state.

Every single thing you did by hand in this leaf, React does for you. And here is why the tower made you do it by hand first: **React is meaningless until manual syncing has hurt you.** To someone who's never felt these four pains, React looks like ceremony and jargon — "why all this machinery to show a list?" To *you*, right now, it should look like water in a desert. That gap — between confusion and relief — is the entire reason this leaf exists before that layer. You've earned the relief. Go feel it in Layer 5.

---

## The mental model to keep

> **UI = f(state). Computing `f` — describing what the interface should look like for a given state — is the easy, honest half. The misery is the *other* half: remembering to re-run `f` on every change, in every place a change can happen, without destroying the focus and scroll the user is relying on, without tangling it into your logic.** That second half is a tax you pay by hand in vanilla JS — and it grows with your app's connections, not its size. **React is the tool that abolishes exactly that tax:** you write `f` once, and it takes over the running of it. You had to feel the tax to understand the tool — and now you have.

---

## Exercises — show me

All in a served page. The bugs are part of the lesson — cause them on purpose.

1. **(Q1)** Build the counter with a `state` object and a `render()` that does nothing but make the DOM match `state`. Show me that no handler ever touches `textContent` directly — they only mutate state and call `render()`. Say what `render` *is*, in the `UI = f(state)` phrasing.
2. **(Q2)** Build the todo: add, toggle-done, delete, and a filter (all / active / done), every change flowing through `render()` which rebuilds the list from `state.todos`. Show me the list always agreeing with the state — the discipline working.
3. **(Q3, pain #1)** Now delete the `render()` call from *one* handler while I watch. Show me the screen silently lying — state correct, DOM stale, no error. Put it back. Explain why "did I remember to re-render everywhere?" is a question that never ends.
4. **(Q3, pain #2)** Add an in-list text field (rename a todo). Start typing, then trigger a `render()` (check another item). Show me your cursor getting destroyed, and explain *why* re-rendering did that — what happened to the element you were typing in.
5. **(Q4)** In one or two sentences of your own: name the single problem all of leaf 5 points at, and name the tool that solves it — and say precisely which by-hand job that tool takes over. This is the sentence you should be able to say before you ever write a line of React.
