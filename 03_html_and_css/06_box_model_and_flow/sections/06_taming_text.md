# Taming text — when words won't fit the box

*Part of Layer 3 — The Web's Materials · Chapter 6: The Box Model & Flow · reading time ~20–30 min · build every example in real files.*

You built a tidy card with a fixed width — and then a user typed a title like `Supercalifragilisticexpialidocious deployment pipeline`, or pasted a raw URL like `https://example.com/very/long/path?token=a8f3c...`, or signed up as `@this_is_a_ridiculously_long_username`. Reload, and the card is *wrecked*: the word refuses to wrap, punches straight through the right border, and either overflows into a horizontal scrollbar or shoves the whole layout sideways. One string of characters with no spaces has beaten every careful width you set. The mirror-image problem is just as common: a card title that's *too long* the ordinary way — three lines where the design has room for one — and you need it to stop at the edge with a graceful `…` instead of pushing the price and the button down out of alignment. Both are the same underlying fact: **text has its own ideas about how to fill a box, and until you learn the controls, those ideas win.** This lesson is those controls.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Back in chapter 2 you learned the browser silently collapses runs of spaces and newlines in your HTML. Which CSS property is the switch for that behavior — and how do you turn it *off* to preserve whitespace, or off *for wrapping* to force a single line?
2. What are the exact three ingredients of the single-line ellipsis (`…`) truncation recipe, and why does removing any one of them break it?
3. A pasted URL with no spaces blows through the right edge of its box. Which one property lets it break mid-word to stay inside — and how is it different from the blunter `word-break`?
4. How do you cut a paragraph off cleanly at, say, three lines with an ellipsis — and why does that recipe still lean on a vendor-prefixed, faintly embarrassing incantation in 2026?
5. Why might the ellipsis recipe that works perfectly today mysteriously fail the moment you put the card inside a flexbox — and where do you go to learn the fix?

---

## `white-space` — the switch behind the collapse

> **Chapter 2 taught you that the browser crushes every run of spaces, tabs, and newlines in your HTML down to a single space, and wraps lines wherever they happen to run out of room. That's not a law of physics — it's a default. What's the switch, and what else can it do?**

The switch is the `white-space` property, and its default is `normal`: collapse runs of whitespace to one space, and wrap onto the next line at word boundaries whenever the text hits the box edge. That's the behavior you've taken for granted since your first paragraph. Now meet the other settings, because each one solves a real problem:

- **`white-space: normal`** — the default. Collapse whitespace, wrap freely. Fine for 99% of prose.
- **`white-space: nowrap`** — still collapse whitespace, but **never wrap**: the text runs on one single line forever, straight out of the box if it has to. On its own this sounds useless — who wants overflow? — but hold it, because it's the load-bearing ingredient in the truncation recipe two sections down.
- **`white-space: pre`** — the opposite of everything: **preserve** whitespace exactly as typed (every space, every newline) and do **not** wrap. This is literally the browser's default for the `<pre>` tag and for `<code>` blocks — it's how source code keeps its indentation instead of collapsing into one mush line. The callback lands here: chapter 2's collapsing wasn't magic, it was `white-space: normal`, and `<pre>` has always just been `white-space: pre`.
- **`white-space: pre-wrap`** — the useful hybrid: **preserve** the whitespace you typed *and* wrap when the line gets too long. This is the setting you reach for when rendering user-typed text — a comment, a chat message — where the line breaks and double-spaces the person actually typed should survive, but a long line should still wrap inside the bubble instead of overflowing.

Build all four in `~/web/`: one `<div>` with a fixed `width`, a chunk of text with deliberate double  spaces and a manual line
break inside it, and cycle `white-space` through the four values, watching in the browser what collapses, what's preserved, and what wraps. Inspect each in DevTools so the property name sticks. The one to *really* sit with is `nowrap`, because you're about to weaponize its overflow.

---

## The single-line ellipsis — the three-ingredient recipe

> **A card title has room for exactly one line. The text is longer. You want it to end at the edge with a clean `…` — the pattern you've seen on a thousand cards, tables, and file lists. What's the recipe, and why does it need three separate properties working together?**

Here it is — memorize it as a unit, because all three lines are load-bearing and dropping any one silently breaks it:

```css
.card-title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

Now the *why* of each ingredient, because this is the difference between copying it off Stack Overflow forever and owning it:

- **`white-space: nowrap`** forces the title onto a single line. Without it the text just wraps to a second line as usual, and there's nothing to truncate — you can't cut off text that politely made room for itself. This is why you sat with `nowrap` a section ago: it manufactures the overflow that the other two lines then tame.
- **`overflow: hidden`** clips whatever runs past the box's edge. You met `overflow` in the sizing lesson as the property that decides what happens to content too big for its box; here it does the actual cutting. Without it, the forced single line just spills out the right side — you've made the problem *worse*, not better.
- **`text-overflow: ellipsis`** is the finishing touch: it tells the browser that where it clips the overflowing text, it should draw a `…` instead of a hard, ugly chop mid-letter. On its own it does *nothing at all* — `text-overflow` only has anything to act on when the other two lines have already produced clipped, non-wrapping overflow. That's the classic bug: someone writes `text-overflow: ellipsis` alone, sees no ellipsis, and concludes CSS is broken. It's not; it's waiting for its two partners.

Build it on a real card in `~/web/`: fixed-width card, a long title, apply the three lines, and watch it end in `…`. Then remove one line at a time and observe exactly how it fails — the wrap when `nowrap` goes, the spill when `overflow` goes, the hard chop when `ellipsis` goes. Three deliberate breakages teach this better than any paragraph.

---

## The word that won't break — `overflow-wrap` vs `word-break`

> **The truncation recipe was for text that's too long *and you want it cut off*. But sometimes you want to keep all the text — you just need that one monstrous unbreakable string (a URL, an email, a hash, a German compound noun) to stop destroying your layout. Wrapping normally only breaks at spaces, and this thing has none. Now what?**

The default wrapping rule is *break between words, at spaces* — which is exactly why a spaceless 90-character URL has nowhere legal to break and shoots out of the box. The fix is one line:

```css
.can-break {
  overflow-wrap: break-word;
}
```

`overflow-wrap: break-word` means: *break normally at spaces when you can, but if a single word is too long to fit the line at all, break it mid-word rather than overflow.* It's the gentle, correct fix for the pasted-URL and long-username problem — it only intervenes on words that would genuinely overflow, and leaves normal text wrapping exactly as before. This one line belongs on basically any container that displays user-supplied strings — comments, usernames, chat, anything a person can type or paste — and it's the reason you'll sprinkle it around defensively once you've been burned once.

There's a blunter cousin worth one honest paragraph: **`word-break: break-all`**. Where `overflow-wrap` only breaks a word as a last resort to prevent overflow, `word-break: break-all` breaks words *whenever the line runs out*, indifferent to whether they'd have fit — chopping ordinary words mid-letter to fill every line edge-to-edge, which makes normal prose look shredded. So reach for `overflow-wrap: break-word` as your default and keep `word-break: break-all` for the rare case: dense tables of codes, or text where you truly want a hard character-grid break. And one line for completeness: `hyphens: auto` (with a `lang` attribute on your HTML) inserts *real* typographic hyphens at proper syllable breaks — nicer than a raw chop, but language-dependent and worth knowing exists rather than reaching for daily.

Build the pain first, as always: put a raw `https://…` long URL inside a narrow fixed-width card with no fix, and watch it detonate the layout. *Then* add `overflow-wrap: break-word` and watch it fold neatly inside. Feel the relief; that's how the property earns its place in your memory.

---

## Clamping to N lines — the multi-line ellipsis

> **Single-line truncation is solved. But a real card usually wants two or three lines of description, then an ellipsis — a *paragraph* clamped to a fixed number of lines. `white-space: nowrap` forces exactly one line, so it's no help here. How do you truncate at line three?**

This is the multi-line clamp, and it's genuinely useful — product cards, article previews, notification lists all want it. Here's the standard-in-practice recipe:

```css
.card-desc {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

`-webkit-line-clamp: 3` is the star: it says *let this text wrap normally, but after three lines, cut it off and add an ellipsis*. Notice what's different from the single-line recipe — there's **no** `white-space: nowrap` (the text is *supposed* to wrap, that's the whole point) and **no** `text-overflow: ellipsis` (the clamp draws its own `…`). You still need `overflow: hidden` to clip.

Now the awkward part, and it's worth naming honestly rather than pretending it's clean: those `-webkit-` prefixes are a fossil. To make line-clamp work you have to opt the element into an ancient, half-abandoned experimental layout mode with `display: -webkit-box` and `-webkit-box-orient: vertical` — a ritual that has nothing to do with what you're trying to express and everything to do with how this feature happened to get implemented years ago. It looks wrong. It *is* wrong, aesthetically. But it works in every browser you'll ship to, it's what every real codebase uses, and so it's what you use — knowing full well it's an incantation, not a design. (A cleaner unprefixed `line-clamp` is arriving; until it's safe everywhere, the `-webkit-` version is the pragmatic call — a small, honest taste of how the web accretes: yesterday's experiment frozen into today's best practice.)

Build it: a card with a long paragraph description, clamp it to 3 lines, resize the card wider and narrower and watch the ellipsis reposition itself as the wrapping changes. Then bump the clamp to 2 and to 5 and see it obey.

**And now the gotcha, planted on purpose:** this clamp recipe (and the single-line one too) will sometimes *mysteriously fail* the moment you drop the card inside a **flexbox** — the text refuses to truncate and blows the layout open again, as if none of your `overflow: hidden` existed. The culprit is a flex-item default called `min-width`, and the one-line cure is `min-width: 0`. Don't apply it blindly yet — just file the symptom, because the **next chapter** is where flexbox and its `min-width: 0` surprise get explained properly. When you hit it (and you will), you'll already know its name.

---

## The mental model to keep

> **Text doesn't fill a box the way a colored `<div>` does — it flows, wraps, and can refuse to break, and `white-space`, `overflow-wrap`, and the clamp recipes are how you take the wheel.** `white-space` is the switch behind chapter 2's whitespace-collapsing: `normal` collapses and wraps, `nowrap` forces one line, `pre`/`pre-wrap` preserve what you typed. Single-line truncation is a *three-part* recipe — `white-space: nowrap` to force one line, `overflow: hidden` to clip it, `text-overflow: ellipsis` to draw the `…` — each part dead weight without the other two. A monster unbreakable string (URL, username, hash) is tamed by `overflow-wrap: break-word`, with `word-break: break-all` as the blunt instrument and `hyphens` as the typographic nicety. Multi-line truncation is the `-webkit-line-clamp` recipe with its slightly embarrassing `display: -webkit-box` ritual — ugly, universal, and correct. And when any of this inexplicably stops working inside a flexbox, the word to remember is `min-width: 0`, waiting for you in the next chapter.

---

## Exercises — show me

Do these in `~/web/` — the taming lines are keepers and stay on your real cards. Narrate *why* each property is there; that's what proves the rung.

1. **(Q1)** Build one fixed-width box with deliberate double-spaces and a manual line break in the text, and cycle `white-space` through `normal`, `nowrap`, `pre`, and `pre-wrap`. Show me each in the browser and tell me which one is the hidden default behind chapter 2's whitespace collapsing — and which one `<pre>` has secretly been all along.
2. **(Q2)** Truncate a long card title to a single line ending in `…` using the three-line recipe. Then remove one line at a time and show me the three distinct ways it breaks — the wrap, the spill, the hard chop — and name which missing ingredient caused each.
3. **(Q3)** Paste a raw 80-plus-character URL into a narrow card and show me it destroying the layout. Fix it with `overflow-wrap: break-word` and show it folding inside. Then tell me, in one sentence, how that differs from `word-break: break-all`.
4. **(Q4)** Clamp a long paragraph to exactly 3 lines with an ellipsis. Show me the `…` appearing, then change the clamp to 2 and to 5 to prove it obeys — and explain to me why the `display: -webkit-box` line has to be there even though it looks like it doesn't belong.
5. **(Q5)** Predict, don't build: if you put your clamped card inside a flexbox next chapter and the truncation suddenly fails, what's the one property name you'll reach for — and what does its value need to be?
