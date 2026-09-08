---
description: Add a new page with a clean URL and update the footer nav everywhere
argument-hint: [page name, e.g. "talks"]
---

Add a new page: $ARGUMENTS

1. **Create `docs/<name>/index.html`** — not `docs/<name>.html`. The clean URL comes from the
   directory-index behavior; GitHub Pages has no `.html` stripping.
2. **Copy an existing sub-page** (`docs/now/index.html` is the simplest) so the head block, the
   `<h1>` that links home, and the `.meta` line all match. Update `<title>`, the description meta,
   and the `.meta` text.
3. **Update the footer on every single page**, including `docs/404.html`. Each footer lists every
   page that exists. On each page, the entry for that page is `<span class="here"
   aria-current="page">` and the rest are `<a>`. Pages not themselves listed in the footer —
   `404.html` and individual posts — have no `here` at all.
   Write footer markup with **no whitespace between tags**: `.sep { margin: 0 8px }` supplies the
   spacing, and HTML whitespace-collapsing would otherwise add gaps on top of it.
4. **Link to it** from wherever it belongs on the home page, if it belongs there.
5. **If the page needs a new component**, add its CSS to `docs/style.css` in the matching commented
   section, using the `:root` custom properties. Never hardcode a hex value.

Then verify every internal href resolves to a real file, and run the PII sweep from `CLAUDE.md`.
