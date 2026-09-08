<!-- Installed as the repo-root CLAUDE.md during SETUP.md Phase 6.
     Fill every {{TOKEN}}. Delete the pattern sections for components the site doesn't use,
     and delete this comment. -->

# CLAUDE.md

Personal site for {{NAME}} — hand-written static HTML/CSS, no build step, no dependencies, no JS
framework. Deployed via GitHub Pages at https://{{USERNAME}}.github.io.

Pages: {{PAGE_LIST}}.

## Repo root vs. `docs/` — the load-bearing split

**GitHub Pages serves from `/docs`, not the repo root.** Everything the live site needs lives under
`docs/`; everything at the repo root — this file, `README.md`, `.claude/` — is committed and visible
on GitHub but structurally unreachable at `https://{{USERNAME}}.github.io`, because Pages only looks
inside `docs/`.

This is why root-relative paths in the HTML (`/style.css`, `/favicon.svg`) resolve correctly: `/`
means "the Pages source root," which is `docs/`, regardless of where the file sits in the git tree.

New root-level project files inherit this protection automatically — no gitignore or config needed.
Don't move site content out of `docs/`, and don't reference root-level files from inside `docs/`;
they aren't served, so the link would 404 in production even though it resolves in a naive local
server rooted at the repo root.

## Local preview

```bash
cd docs && python3 -m http.server 8000   # http://localhost:8000
```

Must run from inside `docs/`. Serving from the repo root resolves paths differently than production
and hides the split entirely.

## Deploy

Push to `main`. Pages serves `/docs` from that branch; changes are live in about 30 seconds. There
is no CI, no build step, no separate deploy command — **the commit is the deploy**.

## New pages get a clean URL

A page meant to live at `/newpage` is `docs/newpage/index.html`, **not** `docs/newpage.html`. This
is the directory-index behavior every static file server applies to a directory request — the same
mechanism that makes `/` resolve to `index.html` — not a GitHub Pages feature. Pages has no
`.html`-stripping the way Netlify and Vercel do, so a flat `newpage.html` is only ever reachable at
`/newpage.html`.

`docs/404.html` is the one deliberate exception: Pages requires that exact flat filename at the
served root for its automatic not-found handling.

## Site architecture

Every page shares one stylesheet (`docs/style.css`) and one visual system: dark background,
monospace type, all-lowercase copy, a single accent colour for links.

**Colours are defined once.** The `:root` block at the top of `docs/style.css` holds all nine
(`--bg`, `--fg`, `--fg-bright`, `--surface`, `--border`, `--border-focus`, `--dim`, `--accent`,
`--accent-2`). Nothing below that block hardcodes a hex value; keep it that way. `favicon.svg` and
`banner.svg` carry their own copies of these values, so retheming means updating them too.

**Type and layout.** One font stack — `'SF Mono', 'Menlo', 'Consolas', monospace` — inherited
everywhere including inputs and buttons. The whole page shell is `max-width: 680px; margin: 0 auto`
on `body`. There are **no `@media` queries** and none are needed: `max-width` handles the page,
`auto-fit/minmax` handles the grids, `flex-wrap` handles the meta rows. All copy is lowercase by
convention in the HTML, not by `text-transform`, so a proper noun can keep its capital.

**Body structure is flat.** No `<main>`, no `<section>`, no `<nav>` — `<h2>` does the sectioning and
content sits as a direct child of `<body>`. Homepage sections are wrapped in
`<!-- section: name -->` … `<!-- /section: name -->` markers.

### The footer is global state

Identical on every page except for which entry is marked current:

```html
<footer>
  &copy;{{YEAR}} {{NAME}}<span class="sep">·</span><span class="here" aria-current="page">home</span><span class="sep">·</span><a href="/contact">contact</a><span class="sep">·</span><a href="/privacy">privacy</a>
</footer>
```

1. It lists **every page that exists** — adding a page means editing every other page's footer.
2. On each page, the entry for that page is `<span class="here" aria-current="page">`, styled as
   plain text rather than a link. Pages not themselves listed in the footer — `docs/404.html` and
   individual posts — have none, since they aren't any of the entries.
3. **No whitespace between tags.** `.sep { margin: 0 8px }` carries the spacing itself, and HTML's
   whitespace-collapsing would otherwise add gaps the CSS didn't intend.

Two separator mechanisms coexist and are easy to confuse. `.card-meta` generates its middots in CSS
(`.card-meta > * + *::before`), so adding or removing a child keeps them correct automatically. The
footer uses real `<span class="sep">·</span>` elements, because there the spacing belongs to the
separator. Inline link rows in prose use literal `&middot;` entities.

<!-- KEEP ONLY IF /contact EXISTS -->
### Script isolation is a privacy claim, not just a habit

`docs/privacy/index.html` asserts that no page loads a third-party script except `/contact`.
`docs/contact/index.html` is the only file with `<script>` tags — one loading hCaptcha
(`web3forms.com/client/script.js`), one handling the form's `fetch` submission. **If a third-party
script is ever added anywhere else, `docs/privacy/index.html` must be updated in the same change**,
or the site is making a false claim about itself. That includes analytics.

### The contact form's hCaptcha guard is not optional boilerplate

Because the form submits via `fetch` rather than a native POST, hCaptcha's injected
`h-captcha-response` field must be checked non-empty *before* the fetch call — Web3Forms rejects an
unsolved captcha server-side with a confusing error otherwise. See the guard in
`docs/contact/index.html` right before the `fetch(...)` call. Don't remove or simplify it.

The `access_key` in that same file is a **public identifier, not a secret**. It only grants "send
mail to the account owner," and Web3Forms' own docs say not to hide it. Don't treat it as something
needing redaction.

The form also has a honeypot (`input.botcheck`, hidden by CSS) and keeps its `action`/`method`
attributes so it still works with JavaScript disabled. Both are deliberate.
<!-- END /contact BLOCK -->

<!-- KEEP ONLY IF THE PROJECTS SECTION EXISTS -->
### Project cards

```html
<div class="project-card">
  <h3><a href="https://github.com/{{USERNAME}}/repo">project name</a></h3>
  <p>one or two sentences on what it does and who it's for.</p>
  <div class="card-meta">
    <a href="https://example.com">docs</a>
    <span class="tag">python</span>
  </div>
</div>
```

The **title is the link**. Never repeat that same URL in `card-meta` — that row is only for links
that go somewhere new. A card with nothing extra to link is the same block with just the
`<span class="tag">`.
<!-- END PROJECTS BLOCK -->

<!-- KEEP ONLY IF THE RELEASES SECTION EXISTS -->
### Release cards — one link per release, not one per platform

```html
<div class="release-card">
  <img class="release-cover" src="/cover-name.jpg" alt="">
  <div class="release-info">
    <h3>release name <span class="tag">ep</span></h3>
    <div class="card-meta">
      <a href="https://example.com">more info</a>
    </div>
  </div>
</div>
```

Inverse of the project card: the title is **plain text**, and the single link in `card-meta` is the
only clickable thing. Platform links go in one line above the list, not on every card. The release
type sits inline with the title after a CSS-generated middot.

**Cover art is downloaded and committed, never hotlinked.** `docs/cover-*.jpg` are local copies
resized to 160×160. Hotlinking someone's CDN would fire a third-party request on every page load —
the same category of thing the privacy page promises doesn't happen outside `/contact`.
<!-- END RELEASES BLOCK -->

<!-- KEEP ONLY IF THE WRITING PAGE EXISTS -->
### Posts

A post lives at `docs/writing/<slug>/index.html`. Copy an existing post directory rather than
writing one from scratch: the title appears in `<title>`, `og:title`, and the `.meta` line, and the
date appears in the `.meta` line and `og:url`'s slug.

Every new post gets a dated `<li>` at the top of `.post-list` in `docs/writing/index.html`, newest
first. Dates are ISO in lists (`2026-08-01`), prose on the post itself (`august 1, 2026`).
<!-- END WRITING BLOCK -->

<!-- KEEP ONLY IF THE GALLERY SECTION EXISTS -->
### Gallery

`.gallery-grid` crops thumbnails square with `aspect-ratio` and `object-fit: cover`, so source
images don't need to be square. Give each image a real `alt` — gallery images are content, unlike
the decorative `alt=""` on the mark and banner. Images are local files in `docs/`, never hotlinked.
<!-- END GALLERY BLOCK -->

## Content constraints

**No email addresses, phone numbers, street addresses, or other personal-identifying information
anywhere in `docs/`.** This is a standing requirement, not a one-time check. Verify before
committing:

```bash
grep -rn 'mailto:\|[A-Za-z0-9._%+-]\+@[A-Za-z0-9.-]\+\.[A-Za-z]\{2,\}' docs/
```

The only acceptable hits are a `users.noreply.github.com` alias.

**Don't add a `mailto:` link or publish an email address.** The contact form exists precisely so the
site never has to. That's a design decision, not an oversight to helpfully fix.

**Commit metadata is published data.** `git config user.email` should be a
`users.noreply.github.com` alias, set repo-locally. Never run `git config --global` here — other
repos may intentionally use a real address.

## Voice

Lowercase, plain-spoken, specific. No marketing register. If a sentence could appear on anyone's
site, it's wrong. Prefer a concrete detail over an adjective.
