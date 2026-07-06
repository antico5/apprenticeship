# Chapter 5 — CSS Fundamentals

Part of [Layer 3 — The Web's Materials](../index.md).

Four chapters in, your `~/web/` site is everything the previous material demanded: valid, semantic, accessible, with landmarks and honest tables and labeled forms. It is also, visually, a page from 1996 — black serif text on white, blue underlined links, one column forever. This chapter introduces the language that fixes that. Not by decorating first, but by building the machinery: what a CSS rule *is*, how the browser decides which elements a rule touches, and — the crown jewel — how it resolves the fight when two rules disagree. Get the cascade/specificity/inheritance model right here and every CSS problem for the rest of your career becomes a debugging exercise instead of a mystery. Get it wrong and CSS stays what it is for too many developers: a thing you poke at until it randomly works.

Keep building in `~/web/` — this chapter starts an external stylesheet that every exercise grows, and that the following chapters keep growing.

## Sections

1. [What CSS is and how to apply it](./sections/01_what_css_is_and_how_to_apply_it.md) — the presentation language: select elements, declare how they look; the three places CSS can live and why the external stylesheet wins; your first `styles.css`, wired up and looping.
2. [Anatomy of a rule, and selectors](./sections/02_anatomy_of_a_rule_and_selectors.md) — `selector { property: value; }`; element, class, id, universal, and attribute selectors; why `.class` is the workhorse and styling by `#id` is usually avoided.
3. [Combinators, pseudo-classes, pseudo-elements](./sections/03_combinators_pseudo_classes_elements.md) — selecting by *relationship* in the tree, by *state* (`:hover`, `:focus`), by *position* (`:nth-child` zebra stripes), and styling things that aren't in your markup at all (`::before`/`::after`).
4. [The cascade, specificity, and inheritance](./sections/04_cascade_specificity_inheritance.md) — the mental-model leaf of the whole CSS half: exactly how the browser picks a winner when rules conflict, why your rule "didn't apply," what `!important` really does, and which properties flow down the tree.
5. [Colors, units & a little math](./sections/05_colors_and_units.md) — hex, `rgb()`, and `hsl()` (the human-friendly one); `px` vs `em` vs `rem` vs `%` vs viewport units, an opinionated table for when to use which, and doing arithmetic across units with `calc()`/`min()`/`max()`.
6. [DevTools for CSS](./sections/06_devtools_for_css.md) — the professional workflow: edit styles live in the browser, read the Computed tab as the cascade's final answer, force `:hover` states, then commit what worked back to the file.

## What's deliberately *not* here

- **The box model, `display`, and layout** — padding/border/margin and document flow are the whole next chapter, [The Box Model & Flow](../06_box_model_and_flow/index.md); Flexbox and Grid come after that.
- **Typography and color *craft*** — this chapter teaches color and unit *syntax*; choosing palettes and type scales that look professional is [chapter 9](../09_styling_and_polish/index.md).
- **Responsive design** — viewport units get a one-line teaser here; media queries and mobile-first are [chapter 8](../08_responsive_design/index.md).
- **Tailwind or any CSS framework** — layers away, deliberately. This chapter is the raw material those tools compress; the specificity leaf even shows you *why* utility CSS can work at all.
