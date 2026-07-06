# Chapter 3 — Semantic HTML

Part of [Layer 3 — The Web's Materials](../index.md).

After [chapter 2](../02_html_fundamentals/index.md) you can build a page that *works*: text, links, images, a valid skeleton. This chapter is about making it *mean something*. The uncomfortable truth that opens it: you could rebuild your whole site out of nothing but `<div>`s and it would look **identical** in the browser — so this chapter has to earn its keep by showing you who, besides your eyes, is reading your markup. Then it hands you the vocabulary professionals use to write for those readers: the landmark elements, honest tables, and the accessibility habits that separate amateur markup from professional markup.

Keep building in `~/web/` — by the end of this chapter, your site from chapter 2 gets restructured with landmarks, gains a real data table, and passes a keyboard-only test.

## Sections

1. [Why semantics matter](./sections/01_why_semantics_matter.md) — the page looks fine with divs everywhere, so who cares? Meet the machines that read your HTML: reader mode, search engines, screen readers, your teammates, and AI agents.
2. [Page landmarks](./sections/02_page_landmarks.md) — the structural vocabulary: `header`, `nav`, `main`, `footer`, `aside`, `section` vs `article`, headings as the document outline — and the screen-reader payoff that makes it all concrete.
3. [div & span — when semantics don't exist](./sections/03_div_span_when_semantics_dont_exist.md) — the unmarked boxes: when they're right, `class` and `id` done properly, and naming things by meaning instead of appearance.
4. [Tables](./sections/04_tables.md) — tables for *tabular data*: the full anatomy (`thead`, `tbody`, `caption`, `scope`, `colspan`), when a table is right vs wrong, and the cautionary tale of table-based layout.
5. [Accessibility fundamentals](./sections/05_accessibility_fundamentals.md) — a11y as craft baseline, not add-on: the levers you already have, keyboard navigation (`tabindex` and the skip link included), why the first rule of ARIA is "don't", and a five-minute screen-reader test drive.

## What's deliberately *not* here

- **Forms and their labels/accessibility** — the whole next chapter, [Forms](../04_forms/index.md).
- **Styling anything** — tables will look plain and that's correct; CSS starts in [chapter 5](../05_css_fundamentals/index.md). (One deliberate exception: section 5 hands over the skip link's visually-hidden CSS as a sealed recipe, taken on faith until the CSS chapters explain it.)
- **JavaScript** — as everywhere in this unit; where a behavior would need it, the text says so and moves on.
