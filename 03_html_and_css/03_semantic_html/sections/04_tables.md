# Tables — for data, and only for data

*Part of Layer 3 — The Web's Materials · Chapter 3: Semantic HTML · reading time ~25–35 min · build every example in real files.*

Some information is genuinely two-dimensional. A price list: each row is a product, each column is a fact about it, and a single cell — "$12" — means nothing until you know both its row (*Margherita*) and its column (*Price*). Try writing that as paragraphs and lists and you'll feel it fight you: you end up repeating the column names in every row, and comparing two products means hunting through prose. What you're missing is an element whose *meaning* is "this data lives in rows and columns."

HTML has one, and it's excellent at its job. It also carries the strangest history of any element in this unit — for about a decade, tables were abused to build *entire page layouts*, and the story of why that died is the best pain-before-abstraction tale in HTML. Both halves — the right use and the cautionary tale — are this section.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What kind of content is a table **for** — and what's the test that tells you a table is right vs wrong?
2. What happened in the table-layout era: why did developers build whole pages out of tables, and why did that practice die?
3. What jobs do `table`, `tr`, `td`, and `th` each do?
4. What do `thead`, `tbody`, `tfoot`, and `caption` add — and who benefits?
5. What does `scope="col"` / `scope="row"` on a `th` do for a screen-reader user, concretely?
6. How do `colspan` and `rowspan` work, and when are they warranted?

---

## The cautionary tale first — how tables conquered the web, and why they lost

> **If tables are for data, why is "never use tables for layout" one of the oldest rules in web development? Who was using them for layout?**

Practically everyone, for about a decade. Here's the story, because it teaches you something about this whole field.

In the late 1990s, CSS barely existed and what existed barely worked. But designers wanted what designers always want: multi-column pages, headers spanning the top, sidebars, precise placement. HTML had exactly one element that could put things side by side in a controlled grid… the table. So the industry built *everything* with them: an outer table for the page frame — one giant row-and-column skeleton where "sidebar" was a `td` and "content" was another `td` — with more tables nested inside for finer placement, sliced-up images glued across cells, and empty cells holding transparent spacer GIFs just to force gaps. View source on a page from 2001 and you'd find tables nested four deep before the first word of content.

And it *worked*, pixel-wise. So why did it die? Count the casualties against what you've learned in this chapter:

- **It was a semantic lie at maximum scale.** The markup screamed "this is rows-and-columns data!" about content that was nothing of the sort. Every machine reader was misled — and screen readers, which announce table dimensions and read cell-by-cell, dutifully narrated the page *as a table*: "table with three columns and five rows…" for what was actually a navigation menu beside an article. Div soup says nothing; table layout says something *false*, which is worse.
- **It was unmaintainable.** Structure and presentation were fused into one tangle. "Move the sidebar to the right side" meant surgically rearranging the skeleton of every page on the site, cell by cell, by hand.
- **It was rigid.** A table wants one fixed grid. Screens stopped cooperating — different sizes, then phones — and a layout welded into markup couldn't adapt.

The industry's escape was CSS taking over layout — content in HTML, arrangement in stylesheets — through a progression of techniques you'll walk yourself in chapters 6–8, ending in flexbox and grid, which are (finally) purpose-built layout tools. Keep this story for that moment: when grid hands you a page skeleton in five lines, part of the relief is knowing people once built that out of *table cells and spacer GIFs*.

The moral for today is the test you'll apply forever: **a table is right when the content is truly two-dimensional — when each cell's meaning depends on both its row and its column.** Price lists, schedules, standings, comparisons: table. A nav menu, a photo gallery, a list of posts, page layout: never — that's a list or a set of elements arranged *by CSS*, later. If you'd lose nothing by reading it as a simple list, it isn't a table.

---

## The anatomy — building a real one

> **So you have genuinely tabular data — a price list. How do you mark it up?**

From the inside out, four elements do the essential work:

- **`<table>`** — the container, declaring: rows-and-columns data.
- **`<tr>`** — a **t**able **r**ow.
- **`<td>`** — a **t**able **d**ata cell: one value.
- **`<th>`** — a **t**able **h**eader cell: not a value but a **label** for a row or column. The `td`/`th` distinction is the heart of table semantics — same reasoning as `h1` vs `div`: one is data, the other *names* data.

A pizzeria's price list, first pass:

```html
<table>
  <tr>
    <th>Pizza</th>
    <th>Size</th>
    <th>Price</th>
  </tr>
  <tr>
    <td>Margherita</td>
    <td>Medium</td>
    <td>$12</td>
  </tr>
  <tr>
    <td>Napolitana</td>
    <td>Medium</td>
    <td>$14</td>
  </tr>
</table>
```

Open it in the browser. It will look **terrible** — cramped, borderless, unstyled. Resist the urge to fix that; there is exactly one old-school presentational attribute you may add while working, `<table border="1">`, to see the grid while you build (drop it in final markup — borders are CSS's job, chapter 5). We are doing structure; ugly-but-honest is this chapter's whole aesthetic.

Note what the markup already achieves: each row reads as a record, each `th` declares a column label, and DevTools' accessibility tree will show a real table with headers — machine-legible in a way no pile of divs could be.

---

## Giving the table its regions and its name

> **Your table has header rows, data rows, maybe a totals row. Landmarks gave the *page* regions — does a table get the same?**

It does, and the reasoning is familiar from this chapter:

- **`<thead>`** — wraps the header row(s).
- **`<tbody>`** — wraps the data rows: the actual records.
- **`<tfoot>`** — wraps summary rows: totals, averages. Optional; use only when there's a genuine summary.
- **`<caption>`** — the table's **title**, written as its first child. This is the table's equivalent of a heading: a screen-reader user browsing a page hears the caption *before* deciding whether to enter the table at all — "Pizza prices, June 2026" tells them whether these forty cells are worth their time. Sighted users get the same courtesy visually. Real data tables deserve captions the way sections deserve headings.

The upgraded price list, with one more column to make it interesting:

```html
<table>
  <caption>Pizza prices — June 2026</caption>
  <thead>
    <tr>
      <th scope="col">Pizza</th>
      <th scope="col">Medium</th>
      <th scope="col">Large</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Margherita</th>
      <td>$12</td>
      <td>$16</td>
    </tr>
    <tr>
      <th scope="row">Napolitana</th>
      <td>$14</td>
      <td>$18</td>
    </tr>
    <tr>
      <th scope="row">Four Cheese</th>
      <td>$15</td>
      <td>$20</td>
    </tr>
  </tbody>
</table>
```

Two things changed beyond the wrappers. The pizza *names* became `th` too — they label their rows, exactly as "Medium" labels its column. And every `th` gained a `scope` attribute — which deserves its own question.

---

## `scope` — the attribute that makes tables navigable blind

> **Picture using this table with your eyes closed, hearing one cell at a time. You land on "$18". Eighteen dollars for *what*?**

This is the genuinely brilliant part of table accessibility, so walk through it slowly. A sighted reader answers "$18 for what?" with a glance: eyes flick left (*Napolitana*), then up (*Large*). Done — so automatic you don't notice doing it. A screen-reader user can't glance. Without help, arrowing through the table yields "$12… $16… $14… $18…" — values stripped of meaning, the *worst possible way* to consume a table.

`scope` is the fix. It tells assistive software which direction each header label applies:

- `scope="col"` — "I label the cells **below** me."
- `scope="row"` — "I label the cells **to my right**."

With scopes declared, the screen reader reconstructs the glance: landing on that cell it announces **"Napolitana, Large, $18"** — the row header, the column header, then the value. Every cell arrives with its full coordinates. The user navigates cell-by-cell with arrow keys and always knows exactly where they are. (For simple grids like this one, modern screen readers can often guess the headers — but *often guesses* is not a professional standard; `scope` makes it explicit, costs you nothing, and becomes essential the moment a table grows complex.) Two words per header cell, and your table works with eyes closed. That ratio — trivial effort, structural payoff — is semantic HTML in miniature.

---

## When cells span — `colspan` and `rowspan`

> **Your schedule has a workshop that runs two hours. Two cells, or one cell twice as tall?**

Real-world grids aren't always perfectly regular. Two attributes let a cell swallow its neighbors:

- **`colspan="n"`** — this cell spans *n* columns.
- **`rowspan="n"`** — this cell spans *n* rows.

A course's weekly schedule, where the Wednesday session runs a double block:

```html
<table>
  <caption>Apprentice week — mornings</caption>
  <thead>
    <tr>
      <th scope="col">Time</th>
      <th scope="col">Monday</th>
      <th scope="col">Wednesday</th>
      <th scope="col">Friday</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">9:00</th>
      <td>Shell practice</td>
      <td rowspan="2">Build session (double block)</td>
      <td>Review</td>
    </tr>
    <tr>
      <th scope="row">10:00</th>
      <td>Reading</td>
      <!-- no Wednesday cell here: the rowspan above occupies it -->
      <td>Mentor 1:1</td>
    </tr>
  </tbody>
</table>
```

Note the bookkeeping in the second row: the spanning cell *occupies* a slot there, so that row writes one fewer cell — miscounting is the classic spanning bug, and the browser's rendering goes visibly wrong when you do (a cell pokes out past the grid's edge), so build with `border="1"` on and you'll catch it instantly.

Use spans when the *data* genuinely spans — a merged time block, a category header stretching across all columns (`colspan` on a `th`). If you find yourself using spans to *arrange* things — pushing content around a grid for visual effect — stop: that's the year 2001 calling, and you know how that story ends. Spanning also makes blind navigation harder even when legitimate, so prefer the regular grid when the data allows it.

---

## The mental model to keep

> **A table states that meaning lives at the intersection of a row and a column — use it exactly when that's true, and never to arrange a page.** Its anatomy mirrors the chapter: `caption` is its heading, `thead`/`tbody`/`tfoot` are its landmarks, `th` vs `td` is label vs data, and `scope` publishes the coordinates a sighted reader gets by glancing. Markup stays pure; making it beautiful is chapter 5's job — and making *pages* out of grids is chapters 7–8's job, with the right tools.

---

## Exercises — show me

All in `~/web/`, shown live in the browser (temporary `border="1"` allowed while building). Each is tagged to the question(s) it proves.

1. **(Q1)** Verdict round, out loud, one sentence of justification each: a pricing page comparing three plans; your site's navigation menu; a train timetable; a photo gallery; league standings; a list of your blog posts with dates. Table or not, and *what test decides*?
2. **(Q3, Q4, Q5)** Build a real price list into a page on your site (pizzas, services you'd offer, anything with 3+ rows and 3+ columns): full anatomy — `caption`, `thead`, `tbody`, `th` for both column *and* row headers, correct `scope` on every one. Then close your eyes while I point at a random data cell, and tell me exactly what a screen reader would announce for it, and which attributes made that possible.
3. **(Q4)** Add a `tfoot` with a genuine summary row (a total, a "from…" price). Tell me why this row belongs in `tfoot` rather than being one more `tbody` row — who gets what from the distinction?
4. **(Q6)** Build a weekly schedule table (your real study week is perfect) that legitimately needs at least one `rowspan` or `colspan`. Show me the cell-count bookkeeping in the row that lost a cell, then deliberately break it — add the extra cell back — and show me how the rendering betrays the bug.
5. **(Q2)** The history check, in your own words, two minutes: why did developers build entire page layouts out of tables, name two of the three reasons the practice died, and tell me which chapter-3 idea it violated *worse* than div soup does — and why worse.
6. **(Q1, Q2)** Find one table in the wild (Wikipedia is full of them) and inspect it in DevTools: show me whether it uses `caption`, `thead`, `th`, and `scope`, and give a verdict — is this a data table used rightly, and how professionally is it built?
