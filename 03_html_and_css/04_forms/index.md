# 04 — Forms: the page talks back

Table of contents for chapter 4 of [Layer 3 — The Web's Materials](../index.md). This is **coverage/order, not a depth spec** — depth is a live dial turned in the room.

Everything you've built so far is one-way: the server sends a page, the browser shows it, the user reads it. Forms are the original — and still fundamental — way traffic flows the *other* direction. This chapter also plants the most important seed of the whole unit: **`action` is a URL and `method` is GET or POST**, which means every form submission is an HTTP request you already know how to read. When you reach the backend layer, you'll recognize everything.

Keep working in `~/web/` — the exercises in this chapter build one realistic **signup form** across all five sections, inspected through query strings and the DevTools Network panel.

1. 📄 [The `<form>` element — the envelope](./sections/01_the_form_element.md) — how a page sends data back with zero JavaScript; `action` and `method`; GET (data in the URL) vs POST (data in the body); `name=value` pairs as the shape of all submitted data; `enctype` and why file uploads demand POST + `multipart/form-data`. **The most important conceptual leaf of the chapter.**
2. 📄 [The input catalog — one element, many personalities](./sections/02_input_catalog.md) — `type` from `text` to `date` to `file`; checkbox vs radio (the shared-`name` grouping insight); `value` and defaults; why the right type is free UX and free validation.
3. 📄 [Labels & structure — every control gets a name tag](./sections/03_labels_and_structure.md) — `label` with `for`/`id`; why placeholder is *not* a label; `fieldset` + `legend`; `autocomplete`; structuring a readable form document.
4. 📄 [Selects, textareas & buttons — the rest of the toolbox](./sections/04_selects_textareas_buttons.md) — `select`/`option`/`optgroup`, `datalist`, `textarea`, and the classic `button` type trap (the Cancel button that submits the form).
5. 📄 [Built-in validation — the browser as first bouncer](./sections/05_builtin_validation.md) — `required`, length/range limits, `pattern`, type-driven checks — and the professional truth that client-side validation is UX, **never** security.
