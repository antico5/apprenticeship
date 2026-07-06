# Accessibility fundamentals — the craft baseline

*Part of Layer 3 — The Web's Materials · Chapter 3: Semantic HTML · reading time ~30–40 min · build every example in real files, and budget 15 extra minutes for the screen-reader test drive.*

Throughout this chapter, one audience kept coming up: the person experiencing your page through a screen reader, a keyboard, or some other channel than a mouse and a good pair of eyes. Landmarks, headings, `alt` text, `scope` — each earned its keep partly through them. Time to face that audience directly.

Here's the reframe this section exists to make, and it's a professional stance, not a technicality: **accessibility is not a feature you add. It's a property your page either has or lost.** Nobody "adds" structural integrity to a finished bridge — it was engineered in, or the bridge is wrong. The good news, and the actual theme of this section: if you've been doing this chapter honestly, *you have already been doing accessibility work all along*. What remains is to make it deliberate, learn the handful of levers you haven't met, and — most importantly — learn to **test** it, because untested accessibility is a guess.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Who benefits from an accessible page? (The answer is much broader than "blind users.")
2. Why is accessibility a legal and professional baseline for a studio, not a nice-to-have?
3. What does POUR stand for, in one line per letter?
4. Which accessibility levers do you *already* have from this unit — and which two are pointers to later chapters?
5. How do you navigate a page by keyboard, what is focus order, and why must focus outlines never be removed?
6. What is ARIA, why is its first rule "don't use it", and what does `aria-label` do?
7. How do you actually *test* a page: keyboard-only, and with a screen reader?
8. Which elements can receive keyboard focus at all — and what do `tabindex="0"`, `tabindex="-1"`, and the never-use-a-positive-`tabindex` rule each mean?
9. What is a skip link, who needs it, and how does the visually-hidden trick let a link exist for the keyboard without cluttering the screen?

---

## Who this is for — wider than you think

> **"Accessibility is for blind users, and my site's audience isn't blind." What's wrong with that sentence?**

Almost everything, starting with the size of the group. Globally, over a billion people live with some disability, and the relevant kinds for the web go far beyond blindness: low vision (far more common than none), color blindness (roughly 1 in 12 men), motor impairments that rule out fine mouse control, deafness (think video captions), cognitive and reading difficulties, and — inevitably, for every one of us — aging eyes and hands.

Then the frame widens again, because impairment isn't a fixed group of *other people* — it's a **situation**:

- **Permanent:** a user with one arm.
- **Temporary:** a user with a broken arm.
- **Situational:** a user holding a baby in one arm.

All three navigate your page one-handed. Build for the first and you've served all three. This shows up everywhere: high-contrast text serves low vision *and* a phone in the sun; keyboard navigation serves motor impairment *and* the power user who hates reaching for the mouse; captions serve deaf users *and* everyone in a quiet office. It even has a name — the **curb-cut effect**, after sidewalk ramps built for wheelchairs that turned out to serve parents with strollers, travelers with luggage, cyclists, everyone. And one more beneficiary you already know from section 1: every machine reader, from crawler to AI agent, consumes exactly the structure accessibility work produces. Accessible pages are simply *better pages*, for everyone, in rough proportion to how far from ideal conditions the visitor is.

One paragraph on the stakes, because you're training for a studio, not a hobby: accessibility is **law** across your future client base. In the US, courts apply the ADA to websites, and thousands of companies get sued over inaccessible sites every year — real lawsuits, real settlements, mostly hitting exactly the small-to-mid businesses that hire studios. The EU's European Accessibility Act made it mandatory for most consumer-facing digital services in 2025. The practical standard both worlds point to is **WCAG** — the Web Content Accessibility Guidelines (you'll typically be asked for "WCAG 2.1 AA"; file the name away). For a studio there's no hiding behind a big company's legal department: when a client's site draws a complaint, the questions come to whoever built it. An engineer who ships accessible work by default isn't being idealistic — they're being *hireable*.

---

## POUR — the whole field in four words

> **Accessibility sounds like a thousand rules. Is there a shape to it?**

Yes. WCAG organizes everything under four principles — POUR. One line each; this is a map to recognize, not a catechism to recite:

- **Perceivable** — every user can *perceive* the content: images have text alternatives, contrast is sufficient, video has captions.
- **Operable** — every user can *operate* the page: everything works by keyboard, nothing traps focus, nothing demands a mouse.
- **Understandable** — content and interface behave predictably: pages declare their language, navigation is consistent, errors explain themselves.
- **Robust** — the page is honest, standard markup that any browser or assistive technology — present or future — can parse. (Sound familiar? This chapter *is* the R.)

When you meet a specific rule in the wild, it hangs off one of these four. That's the whole taxonomy.

---

## The levers you already have

> **What have you already done, in this unit, that was accessibility work all along?**

More than you'd guess. Run down the list and check yourself against it — this table is also your permanent pre-ship audit list:

| Lever | Where you learned it | What it does |
|---|---|---|
| **`alt` text on images** | Ch. 2 | The image's content for anyone who can't see it — and the crawler, and the broken-image fallback. |
| **Heading hierarchy** | Ch. 2 + this chapter | The outline screen-reader users navigate by; one `h1`, no skipped levels, chosen by structure. |
| **Landmarks** | This chapter | The region map: jump to `main`, skip the nav, find the footer — without sight. |
| **Table semantics** | This chapter | `caption` + `th scope` give every cell its coordinates, eyes closed. |
| **`lang` on `<html>`** | Ch. 2 skeleton | Tells the screen reader which *pronunciation engine* to use. `lang="en"` read as Spanish is genuinely unintelligible — one attribute prevents it. |
| **Link text that says where it goes** | Ch. 2, sharpened here | See below. |
| **Labels on form fields** | **Ch. 4 — pointer** | Every input needs a programmatically attached name; the heart of next chapter's a11y. |
| **Color contrast** | **Ch. 9 — pointer** | Text must stand off its background by a measurable ratio; the actual ratios and the DevTools contrast checker are chapter 9's — for now, just know the lever exists. |

Two of these deserve a sharpening pass right now.

**Link text.** Screen-reader users routinely pull up a list of *all links on the page* — links read out of context, navigated as a menu. Now imagine that list when every link says **"click here"**: *click here, click here, read more, here, click here.* Which one goes to the pricing? No way to know without leaving the list and hunting for context — the exact work the list exists to avoid. The rule: **link text must say where the link goes, standing alone.** "See our [pricing]" beats "for pricing, [click here]" — and as a bonus, descriptive link text is also one of the clearest signals search engines use. Same act, two audiences, as always.

**`lang`.** You've been writing `<html lang="en">` since chapter 2 as skeleton boilerplate. Now you know its job: it selects the voice and pronunciation rules for the whole page. If you ever build a Spanish-language page, `lang="es"` — and for a paragraph quoted in another language, the attribute works on any element: `<p lang="es">`.

Look at the table once more. Six of eight levers: *already yours*. The professional gap between you and an inaccessible page was never exotic knowledge — it's whether the basics were done honestly.

---

## The keyboard — the test your pages haven't taken yet

> **Unplug your mouse. Can you still use your site?**

For many users this isn't a stunt — it's every day: motor impairments, tremors, RSI, power users, and notably every screen-reader user (a screen reader is *driven* by keyboard). The mechanics take one minute to learn:

- **`Tab`** — jump to the next interactive element (link, button, form field). **`Shift+Tab`** — previous.
- **`Enter`** — activate the focused link or button.
- The element that currently "has the keyboard" is said to have **focus**, and the browser draws a visible ring around it — the **focus outline**.

Go do it — really: open your `index.html` and press `Tab` repeatedly, hands off the mouse. Watch the ring hop between your links. Two things to evaluate:

**Focus order.** Focus moves in **DOM order** — the order elements appear in your markup, top to bottom. On your honestly-structured pages, that already matches the visual reading order, and it cost you nothing: semantic structure paying out again. (In the layout chapters you'll gain the power to make things *appear* somewhere other than where the markup puts them — and this is exactly why that power needs care: the eye follows the layout, the keyboard follows the markup, and a mismatch leaves keyboard users hopping around the page at random.)

**Who's in the tab order at all — and `tabindex`.** `Tab` doesn't visit everything; it visits **interactive elements** — links, buttons, form fields. A `div` styled to look clickable is not on the list: a keyboard user can *see* it, but no number of `Tab` presses will ever reach it. Note what that means for the fake-button div you'll meet below — it fails keyboard users before a screen reader even enters the picture, one more reason the real `<button>` wins. For the rare, legitimate day you must make something focusable that natively isn't, HTML has the **`tabindex`** attribute: `tabindex="0"` adds the element to the tab order *at its natural DOM position* — no jumping the queue, just "include me." Its sibling `tabindex="-1"` does the opposite half: it keeps the element *out* of the `Tab` sequence but lets JavaScript move focus to it on demand — Layer 4 territory; recognize it in the wild, don't reach for it yet.

And one rule to install permanently, because it's a classic on code-review checklists: **never use a positive `tabindex`** (`tabindex="1"`, `"2"`, …). It looks like a quick fix for a wrong focus order, but it hijacks the queue — positive values jump ahead of *everything else on the page*, in their own parallel numbering that every future edit silently breaks. The real fix for a wrong focus order is the one you already know: fix the DOM order. `0` and `-1` are the only two values a professional writes.

**The focus outline.** Here's this section's villain story. That focus ring is, for a keyboard user, *the mouse cursor*: remove it and they are instantly lost — focus is somewhere, `Enter` will activate something, and there is no way to know what. Yet for years, developers and designers found the ring "ugly" and removed it — one line of CSS (`outline: none` — recognize it as a crime scene when you see it; you'll be able to write CSS soon, and this is the first thing you'll know never to write). It became so widespread that "restore the focus outlines" is a standard item in accessibility remediation contracts. The professional rule: **the focus indicator is load-bearing. Never remove it.** Restyle it, later, sure — visible always. (And the prohibition has a modern happy ending waiting in the CSS chapters: a selector called `:focus-visible` is how professionals style a strong ring for keyboard users *without* flashing it at mouse users on every click — the "ugly" complaint dissolves; nobody has to live with it, they just have to stop solving it by blinding people.) And here's the quiet supporting fact: everything focusable so far — links, and soon buttons and inputs — got its keyboard support *for free, from the browser*, because you used the native element. Hold that thought; it's the next question.

---

## The skip link — your first CSS recipe, taken on faith

> **Your `Tab` test just made you press `Tab` through the entire nav to reach the content. Keyboard users do that on *every page* of *every site*. What's the fix?**

Screen-reader users have an escape hatch — their landmark menu jumps straight to `main`. But a sighted keyboard user (RSI, tremor, power user) has no landmark menu: `Tab` is all they've got, and your fifteen nav links stand between them and the content on every single page load. The standard fix is the **skip link**: a link that is the *very first* focusable thing on the page, reading "Skip to main content", pointing at the main region — and *visually hidden until it has focus*. Mouse users never see it. A keyboard user presses `Tab` once, the link pops into view, `Enter`, and they're at the content. Press `Tab` on the first load of Wikipedia or GitHub and watch — it's been hiding there all along.

The markup half you fully understand already — it's a chapter-2 fragment link doing accessibility work:

```html
<body>
  <a class="visually-hidden" href="#main-content">Skip to main content</a>
  <header>…</header>
  <main id="main-content">…</main>
```

The hiding half is CSS, which you don't have yet — so here it is as a **sealed recipe**. Paste it into a `<style>` block in your page's `<head>` (that's a forward reference too; chapter 5 introduces `<style>` properly), and take it on faith for now: you'll fully understand each line after the CSS chapters, and a later chapter formalizes it as a reusable utility class in your toolkit.

```html
<style>
  .visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    margin: -1px;
    padding: 0;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }
  .visually-hidden:focus {
    position: static;
    width: auto;
    height: auto;
    margin: 0;
    clip-path: none;
    white-space: normal;
  }
</style>
```

The *idea* is worth owning even while the lines stay sealed: the first block makes the element **visually hidden but present** — it paints no pixels and takes up no space, yet it's still real content in the accessibility tree, so screen readers announce it and `Tab` reaches it. (That is *not* the same as the ways of hiding that remove content from everyone, assistive tech included — a distinction chapter 5 makes precise.) The second block undoes the hiding the instant the link gains focus — that's the pop-into-view. And the trick is bigger than skip links — visually-hidden text is the standard way to hand a screen reader extra context with no visual footprint — which is exactly why it graduates to a permanent utility class later.

---

## ARIA — powerful, and the first rule is *don't*

> **You'll see attributes like `role="button"` and `aria-expanded` all over real sites. What are they, and should you be using them?**

**ARIA** (Accessible Rich Internet Applications) is a large set of attributes that let markup make *claims* to assistive technology: `role="button"` claims "this element is a button," `aria-expanded="false"` claims "this thing I control is currently collapsed," and dozens more. It exists because complex JS-built interfaces (custom dropdowns, tab panels, modals — Layer 4+ territory) construct things out of divs that native HTML has no element for, and screen readers need to be told what those constructions are.

So it's legitimate — and the official **first rule of ARIA** is still: **don't use ARIA if a native element does the job.** The reasoning cuts deep, so take it slowly. ARIA is *only claims*. `role="button"` on a div tells the screen reader "button!" — but gives you none of what makes a button a button: no keyboard focus, no `Enter`/`Space` activation, nothing. The screen-reader user is now *promised* a button that doesn't respond like one — **worse than no claim at all**, because a bare div at least doesn't lie. Making that div genuinely button-like takes a pile of JavaScript that `<button>` ships built-in, tested, free. Native elements *are* the promise and its fulfillment welded together; ARIA is the promise alone, with fulfillment left as your homework. (Audits of millions of homepages keep finding the same thing: pages using ARIA average *more* accessibility errors than pages that don't — the tool meant for experts mostly multiplies amateur mistakes.) Your career-long default, in one line: **reach for the native element first, second, and third; earn ARIA later, when you build things HTML truly has no element for.**

One ARIA attribute *is* worth having in hand today: **`aria-label`** gives an element an accessible name when there's no visible text to provide one. The canonical case — an icon-only link:

```html
<a href="https://github.com/myUser" aria-label="myUser on GitHub">
  <img src="images/github-icon.png" alt="">
</a>
```

Without it, a screen reader has nothing to announce but the URL. With it: "myUser on GitHub, link." (Note the deliberately empty `alt=""` — the icon is decoration here; the *link* carries the name. Empty alt is the correct way to tell a screen reader "skip this image" — chapter 2's `alt` story completing itself.) If the link had visible text, `aria-label` would be wrong — no visible text, no ARIA needed. That's the first rule, applied.

---

## Test drive — five minutes that will change how you build

> **You can't know your page works by keyboard or screen reader without trying it. So — how do you try it?**

Two tests, both on your own `~/web/` site. The first you've started already: **keyboard-only**. The full protocol is the exercise below — every page, `Tab` from top to bottom, no mouse allowed.

The second: **use a screen reader, once, for five minutes.** On Ubuntu the screen reader is **Orca**, and it's already installed: toggle it with `Super+Alt+S` (same shortcut to turn it off — memorize *that half first*), and it starts reading whatever has focus. In Firefox, on your page: arrow down/up to move through content line by line; `H` jumps to the next heading; `K` to the next link. Then close your eyes and try to get from the top of your site to a specific post. Expect it to feel overwhelming and slow — real users are far faster, but *you're not doing this to become proficient*. You're doing it because five minutes of hearing your own page — headings landing as navigation, your landmarks announced as regions, and every sloppy `alt` or "click here" turning into an audible stumble — will teach your hands more than any list of rules. Every developer remembers their first five minutes with a screen reader. Go have yours.

And then the habit that makes this whole section stick, the actual deliverable of this lesson: **accessibility is checked at build time, not bolted on.** Retrofitting is miserable and expensive — a hundred images need `alt` archaeology, heading levels are load-bearing for styling done wrong, the audit becomes a project. The professional version costs minutes because it's continuous: honest elements as you write (this chapter's whole content — you're doing it), the audit-table scan and a thirty-second `Tab`-through before calling any page done. From this chapter on, "keyboard-tested" is part of your definition of *finished* — including the capstone rubric at the end of this unit.

---

## The mental model to keep

> **Accessibility is a property your page has or lost — engineered in, like structural integrity, never bolted on.** It serves a vast and eventually universal audience (permanent → temporary → situational), it's the law in your client markets, and its levers are overwhelmingly things you already do: honest structure, real alternatives, visible focus. Prefer native elements — they keep the promises ARIA only makes — and trust nothing you haven't tested with your own `Tab` key and five humbling minutes of Orca.

---

## Exercises — show me

All on your `~/web/` site, demonstrated live. Each is tagged to the question(s) it proves.

1. **(Q4)** Run the audit table against your whole site, page by page, out loud: `alt` on every image (including *deliberately empty* `alt` on any decorative one — tell me why empty is correct there), heading hierarchy clean, landmarks present, `lang` set, table semantics in place. Fix anything that fails, and show me the diff of at least one real fix.
2. **(Q4)** Hunt down every link on your site whose text doesn't say where it goes ("click here", "read more", bare "here") and rewrite it. Then show me the before/after of the worst one, and tell me the two audiences (human and machine) the rewrite serves.
3. **(Q5)** The keyboard test, live, mouse physically pushed aside: `Tab` through your `index.html` top to bottom while narrating — "now focus is on…, the ring is visible, order matches reading order." If anything focusable is unreachable or the order surprises you, explain why in terms of DOM order.
4. **(Q5)** In one sentence each: what is the focus outline *for*, who wrote `outline: none` all over the early web and why, and what's your professional rule about it?
5. **(Q6)** Add an icon-only link to your site footer (any icon image you have — GitHub, email) with a correct `aria-label` and empty `alt`. Then justify both attributes in one sentence each — and tell me why `aria-label` would be *wrong* if the link had visible text next to the icon.
6. **(Q6)** The first rule of ARIA, in your own words, with the mechanism: why is `role="button"` on a div *worse* than the div alone, and what does `<button>` give you that the claim doesn't?
7. **(Q7)** The Orca test drive: turn it on (`Super+Alt+S`), navigate your own site for five minutes — jump by headings with `H`, links with `K`, enter your price table and move cell by cell (hear the `scope` headers announced) — then turn it off and tell me the one thing that surprised you most and the one fix it made you want to make. Make that fix.
8. **(Q1–Q3)** Bring to the next session, spoken, no notes: the permanent/temporary/situational triple with your own example, one sentence on why a studio can't treat a11y as optional, and POUR from memory — with the letter this chapter has mostly been about.
9. **(Q5, Q8)** Before touching the keyboard: write down, on paper, the exact stop-by-stop focus order you predict for your `index.html` — skip link included. Then `Tab` through and check the prediction. Finish with two sentences: why does a clickable-looking `div` never appear in that list, and what's the rule about positive `tabindex`?
10. **(Q9)** Add the skip link to every page of your site: the sealed `<style>` recipe in `head`, the visually-hidden link as the first thing in `body`, `id="main-content"` on your `main`. Demonstrate it live: load a page, press `Tab` once — the link appears out of nowhere — press `Enter`, and show that the next `Tab` lands inside `main`, nav skipped. Then tell me honestly which lines of the CSS you don't understand yet, and why that's fine for now.
