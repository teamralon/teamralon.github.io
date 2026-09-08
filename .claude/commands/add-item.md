---
description: Add a project card, a release, or a writing post
argument-hint: [what to add, e.g. "project: my-repo" or "post: title"]
---

Add a new item to the site: $ARGUMENTS

Copy the markup pattern from an existing sibling in the same section rather than writing it fresh —
`CLAUDE.md` documents each pattern and its rules. Then:

**For a project card:** add a `.project-card` to the `.project-grid` in `docs/index.html`. The title
is the link to the project. Don't repeat that same URL in the `card-meta` row — only add links that
go somewhere new. One `<span class="tag">` for the language. If a repo name was given, pull the real
description and language with `gh repo view <name> --json description,primaryLanguage,homepageUrl`
and rewrite the description in the site's voice (lowercase, concrete, no marketing register).

**For a release:** add a `.release-card` to the `.release-list`. The title is plain text, never a
link — the single "more info" link in `card-meta` is the only clickable thing on the card. Download
the cover art to `docs/` and reference it locally at 160×160; **never hotlink** a CDN.

**For a post:** copy `docs/writing/example-post/` (or an existing post directory) to a new slug
directory, update the title in all three places (`<title>`, `og:title`, the `.meta` line) and the
date in both, then add a dated `<li>` to the `.post-list` in `docs/writing/index.html` — newest
first — and to the writing section of `docs/index.html` if it lists recent posts there.

Afterwards: check the internal links resolve, and run the PII sweep from `CLAUDE.md`.
