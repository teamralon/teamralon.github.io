---
description: Add a project card to the homepage
argument-hint: [repo name, e.g. "teamralon/some-repo"]
---

Add a new project card to the site: $ARGUMENTS

Copy the markup pattern from an existing `.project-card` in `docs/index.html`'s `.project-grid`
rather than writing it fresh — `CLAUDE.md` documents the pattern and its rules.

The title is the link to the project. If the repo is public, link straight to it; `teamralon` repos
are often private (like `glasshole`), in which case link to that project's own page on this site
instead (e.g. `/glasshole/`) — never link to a private repo URL, visitors can't see it. Don't
repeat that same URL in the `card-meta` row — only add links that go somewhere new. One
`<span class="tag">` for the platform or language.

If a repo name was given and it's accessible, pull the real description with
`gh repo view <name> --json description,primaryLanguage,homepageUrl,isPrivate` and rewrite it in the
site's voice (lowercase, concrete, no marketing register). If it's private and `gh` can't read it,
ask for a one-line description instead of guessing.

Afterwards: check the internal links resolve, and run the PII sweep from `CLAUDE.md`.
