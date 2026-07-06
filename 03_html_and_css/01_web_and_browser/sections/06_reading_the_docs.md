# Reading the docs: MDN, caniuse, and Baseline

*Part of Layer 3 — The Web's Materials · Chapter 1: The Web & the Browser · reading time ~15–25 min · have MDN open as you read.*

Sometime soon — probably this week — a tutorial or blog post will show you something wonderful: a tag or a CSS property that does *exactly* what you need, in one line. You'll want to use it immediately. But hold on: that post was written by someone, at some point in time, testing in some browser. Will it work in *your users'* browsers — the slightly old Safari on someone's iPad, the locked-down Chrome on a corporate laptop? The web doesn't ship as one product with one version number, and "I saw it in a tutorial" is not a support guarantee. This lesson gives you the sixty-second way to know for sure — and the reference habit you'll lean on for every tag and property in the rest of this unit.

---

## Questions you'll be able to answer

1. Why can an HTML or CSS feature work in one browser and not another — and why does "is this supported?" even come up?
2. Where is *the* reference for HTML and CSS, and how is an MDN page laid out — where's the browser compatibility table?
3. How do you get a quick support picture for any feature on caniuse.com?
4. What does a **Baseline** badge mean, and what's the difference between *newly available* and *widely available*?
5. How do you answer "could we use feature X?" like a professional — before writing a line of it?

---

## One web, many browsers

> **You write one page. Why would it behave differently for different people?**

Because "the web" is a set of written standards — and a **browser** is one program's attempt to implement them. Chrome, Firefox, and Safari are separate programs, built by separate teams, released on their own schedules. When a new HTML element or CSS property is specified, it doesn't spring into existence everywhere at once: one browser ships it first, the others follow months or years later, and each user only gets it when their browser actually updates. Some users update the day a release drops; some are on a five-year-old tablet whose browser will never see the feature at all.

So every feature has a **rollout story**: specified → shipped by the first browser → shipped by the rest → eventually so old it's simply *the web*. Ask about any two features and you'll land at different points on that timeline. Which means "does CSS have X?" is the wrong question. The right question — the one this lesson teaches you to answer in under a minute — is: *which browsers have X, since when, and is that good enough for our users?*

---

## MDN: the web's man pages

> **In Layer 1, the move for any unknown command was `man`. You're about to meet dozens of tags and hundreds of CSS properties. Where's *their* man page?**

**MDN Web Docs** — `developer.mozilla.org`. It is to HTML and CSS what `man` pages were to the shell: the reference, not a tutorial — precise, complete, and current. The habit transfers whole: unknown tag or property → look it up → read the reference *before* asking. Install the search reflex now: type `mdn` plus the thing into any search engine (`mdn dialog`, `mdn font-size`) and the right page is virtually always the first hit.

Every element and property page has the same skeleton, so learn it once:

- **Summary** — one or two paragraphs: what the thing is *for*. Often with a live "Try it" box you can edit right on the page.
- **Syntax / attributes / values** — the precise contract: what you can write, what each value means. Dense, like a `man` page's OPTIONS section — you skim it now, you'll read it closely later.
- **Examples** — working snippets. Usually the fastest way to *get* a feature.
- And at the very bottom, the part most beginners never scroll to: the **browser compatibility table**. Rows are the feature and its sub-features; columns are browsers (desktop and mobile); each cell is the version that first shipped it — a green `37` means "supported since version 37," a red mark means not supported, a footnote marker means "supported, with caveats — read the note."

That table is the ground truth for this whole lesson. Everything else — caniuse, Baseline — is a faster way of reading what it says. From today, MDN lives in an open tab next to DevTools for the rest of the unit; every tag and property the coming chapters introduce, you're expected to have *seen the page* for.

---

## caniuse.com: the quick check

> **You don't always need the full man page — sometimes you just want a fast yes or no. Where's the quick check?**

**caniuse.com**. Type a feature name into its search box and you get a wall of colored cells: browsers across the top, versions running down, green for supported, red for not, olive for partial. Two things make it worth having alongside MDN:

- The **global usage number** — it knows roughly what share of real-world web users are on each browser version, so it can tell you "this feature reaches ~96% of users," which is often the exact number a decision needs.
- The **notes** — partial support is the tricky case ("supported, except when…"), and caniuse's notes tab spells out the exceptions.

Division of labor: MDN to *understand* a feature, caniuse to *size up* its support in one glance. Same underlying facts, two instruments.

---

## Baseline: the one-word verdict

> **Compat tables are precise but noisy — five browsers, two platforms, footnotes. Is there a short answer?**

There is, and it's recent enough that plenty of working developers haven't caught up to it: **Baseline**. It's a shared label — you'll see the badge at the top of MDN pages, on caniuse, all over official docs — that condenses the whole table against a core set of browsers (Chrome, Edge, Firefox, Safari — desktop and mobile) into one of three states:

- **Newly available** — the feature now works in the *latest* version of every core browser. Interoperable as of the date shown — but users on older versions, and there are always many, don't have it yet.
- **Widely available** — it's been newly available for **30 months**. Enough of the world has updated that you can use it without a second thought. This is the *safe default*.
- **Limited availability** (no badge, or an explicit "limited" marker) — at least one core browser still lacks it. Treat it as an experiment, not a material.

Notice what the two levels encode: exactly the rollout story from the first section, with the 30-month clock standing in for "how long the world takes to update." Rules of thumb worth keeping: **widely available → use freely. Newly available → fine for many projects, but ask who your users are first. Limited → not yet — or not without a fallback.** (CSS also gives you an in-language way to ask the user's *own browser* "do you support this?" and provide a fallback when it doesn't — that tool arrives in a later chapter.)

---

## The habit: check before you adopt, cite when you propose

> **A teammate asks in code review: "will this work for our users?" What does a good answer look like?**

Two habits, and they're what separate a professional from a tutorial-follower:

**Check before you adopt.** Any feature you haven't already verified is safe gets the sixty-second check before it goes into real work: MDN page → Baseline badge → if it's not *widely available*, caniuse for the details. This matters most precisely when a tutorial made something look effortless — posts age, and a technique that was cutting-edge (or hacky-but-necessary) when written may be superseded, or still not safe. The reference is current; the blog post is a snapshot. Trust the reference.

**Cite support when you propose.** In review, "should be fine, I saw it in a post" is a shrug. "Baseline widely available since 2023 — MDN link attached" is an answer: specific, checkable, closed in one glance. This is the ask-good-questions discipline from Layer 1 running in reverse — the same evidence-first standard, applied to your *answers*. You've already learned to bring "here's what I ruled out" when asking; now bring "here's the support data" when proposing.

One refinement that makes the habit senior rather than mechanical: **"supported" always means "supported for *our* users."** A public site serving the whole world holds the widely-available bar. An internal tool for a client whose IT department manages everyone's Chrome can adopt newly-available features the day they land. The check is the same sixty seconds either way — what changes is where you set the bar, and knowing to ask that question is the actual skill.

---

## The mental model to keep

> **The web is one set of standards implemented by many browsers on their own schedules — so every feature has a support story, and you never have to guess it.** MDN is the reference (`man` pages for the web — compat table at the bottom), caniuse is the quick check with real usage numbers, and Baseline is the one-word verdict: *widely available* is the safe default, *newly available* means know your users, *limited* means not yet. Check before you adopt; cite support when you propose.

---

## Exercises — show me

1. **(Q2)** Using the search reflex (`mdn` + the name), find the MDN page for the `dialog` element. Walk me through the page's skeleton — summary, attributes, examples — then scroll to the **browser compatibility table** and read me one cell: which version of which browser first shipped it.
2. **(Q3)** Look up `text-wrap` on caniuse.com. Tell me the global usage percentage, name one browser and the version where support starts, and open the notes — is there any partial-support caveat?
3. **(Q4)** Find the Baseline badge on two MDN pages: one feature that's **widely available** and one that's **newly available** or **limited**. Read me each badge, then explain in your own words — including the 30-month clock — why the two labels differ.
4. **(Q1, Q5)** I ask: *"Could we use CSS masonry layout on a client project today?"* Bring me the answer as one review-ready sentence: your verdict, the Baseline status or key compat facts behind it, and a link. Whatever the verdict turns out to be, it's the evidence that makes the sentence good.
5. **(Q5)** Pick any HTML/CSS feature from something you've read this week — a tutorial, a post, this training — and run the full sixty-second check on it: MDN page found, Baseline status read, and your one-line verdict for a public website versus an internal tool with managed browsers.
