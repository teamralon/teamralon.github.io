# CLAUDE.md

Org site for team ralon — hand-written static HTML/CSS, no build step, no dependencies, no JS
framework. Deployed via GitHub Pages at https://teamralon.github.io.

Pages: home, glasshole, support, contact, privacy.

## Repo root vs. `docs/` — the load-bearing split

**GitHub Pages serves from `/docs`, not the repo root.** Everything the live site needs lives under
`docs/`; everything at the repo root — this file, `README.md`, `.claude/` — is committed and visible
on GitHub but structurally unreachable at `https://teamralon.github.io`, because Pages only looks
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
`--accent-2`). Nothing below that block hardcodes a hex value; keep it that way. `--accent` is the
team ralon brand orange (`#ff6a00`), sampled from the logo files in
`~/Dropbox/Team Ralon/Logos/TR Team Ralon/TR logo/for web`. `favicon.svg` and `banner.svg` carry
their own copies of these values, so retheming means updating them too.

**The mark.** `docs/favicon.svg` embeds the actual TR logo (recoloured to `--accent`, alpha
preserved) as a base64 PNG, rather than a font glyph — it's a hand-drawn mark, not type. If the logo
ever changes, regenerate the embedded PNG from a source file in the Dropbox logos folder and redo
the recolour (keep the alpha channel, replace RGB with the accent hex).

**Type and layout.** One font stack — `'SF Mono', 'Menlo', 'Consolas', monospace` — inherited
everywhere including inputs and buttons. The whole page shell is `max-width: 680px; margin: 0 auto`
on `body`. There are **no `@media` queries** and none are needed: `max-width` handles the page,
`auto-fit/minmax` handles the grids, `flex-wrap` handles the meta rows. All copy is lowercase by
convention in the HTML, not by `text-transform`, so a proper noun can keep its capital.

**Body structure is flat.** No `<main>`, no `<section>`, no `<nav>` — `<h2>` does the sectioning and
content sits as a direct child of `<body>`. The homepage `projects` and `elsewhere` sections are
wrapped in `<!-- section: name -->` … `<!-- /section: name -->` markers.

### The footer is global state

Identical on every page except for which entry is marked current:

```html
<footer>
  &copy;2026 team ralon<span class="sep">·</span><span class="here" aria-current="page">home</span><span class="sep">·</span><a href="/glasshole/">glasshole</a><span class="sep">·</span><a href="/support">support</a><span class="sep">·</span><a href="/contact">contact</a><span class="sep">·</span><a href="/privacy">privacy</a>
</footer>
```

1. It lists **every page that exists** — adding a page means editing every other page's footer.
2. On each page, the entry for that page is `<span class="here" aria-current="page">`, styled as
   plain text rather than a link. `docs/404.html` is the one page with no `here` at all, since it
   isn't any of the five entries.
3. **No whitespace between tags.** `.sep { margin: 0 8px }` carries the spacing itself, and HTML's
   whitespace-collapsing would otherwise add gaps the CSS didn't intend.

Two separator mechanisms coexist and are easy to confuse. `.card-meta` generates its middots in CSS
(`.card-meta > * + *::before`), so adding or removing a child keeps them correct automatically. The
footer uses real `<span class="sep">·</span>` elements, because there the spacing belongs to the
separator. Inline link rows in prose use literal `&middot;` entities.

## Glasshole (the app)

The current name is a placeholder — see `## shipping the glasshole page` below before treating it as
final anywhere outside this repo.

`docs/glasshole/index.html` is the app's page. Support and privacy are **not** nested under it —
`docs/support/index.html` and `docs/privacy/index.html` (merged with this website's own privacy
content) are top-level pages, since there's currently only one app and no reason for two privacy
pages to exist. The app's own repo (`teamralon/glasshole`, private) points its App Store submission
at `https://teamralon.github.io/support` and `/privacy` via `fastlane/Deliverfile` — keep those two
files in sync if either URL ever moves.

The app page currently says "in development" with no download link — there's no shipped app yet.

## Sizerizer (the app)

`docs/sizerizer/support/` and `docs/sizerizer/privacy/` are the support and privacy pages for the App
Store listing of `lisaralon/sizerizer` (private). They are standalone: they carry their own footer and
are not in the shared one. Keep both URLs working, the listing points at them.

## Shipping the glasshole page

When the app is ready to ship:

1. Replace the `<h2>where it's at</h2>` paragraph on `docs/glasshole/index.html` with a real
   download link once there's an App Store listing: `https://apps.apple.com/app/id<APPLE_ID>`.
   Don't add one before then — a page with a broken or placeholder download button is worse than a
   page that says plainly it isn't out yet.
2. The template has no button component. Reuse the existing inline-link-row or `.card-meta` pattern
   rather than importing the pill-button CSS from `glasshole/docs/index.html` — that file hardcodes
   `#007AFF` and a gradient, which breaks the one-place-for-colour rule in this repo.
3. An App Store badge image, if used, must be downloaded and committed to `docs/`, never hotlinked
   from Apple's CDN — same rule as release cover art.
4. **The app's display name will change** (glasshole is an explicit working title per
   `glasshole/NOTES.md`). When it does: update the footer label on all 6 files, plus `<title>`,
   `og:title`, and the `.meta` line on `docs/glasshole/index.html`. If a second app arrives later and
   needs its own support/privacy split from this one, that's the point to reconsider whether
   `/support` and `/privacy` should stay single pages or grow per-app sections — don't preemptively
   split them now for a product that doesn't exist yet.
5. Bump the "effective" date on `docs/privacy/index.html` whenever the app's data handling changes —
   especially if analytics or an account system is ever added, which would also falsify the current
   "no third-party services" section.
6. Once these pages are live, `glasshole/docs/README.md` (which currently says they're "planned, not
   yet created") and `glasshole/docs/{index,privacy,support}.html` (superseded drafts) should be
   updated or removed — that's a change to the other repo, flag it rather than doing it silently
   from here.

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
attributes so it still works with JavaScript disabled. Both are deliberate. This form is also the
only support channel for glasshole — its privacy and support pages point here rather than
publishing an email address.
<!-- END /contact BLOCK -->

<!-- KEEP ONLY IF THE PROJECTS SECTION EXISTS -->
### Project cards

```html
<div class="project-card">
  <h3><a href="/glasshole/">glasshole</a></h3>
  <p>one or two sentences on what it does and who it's for.</p>
  <div class="card-meta">
    <span class="tag">ios</span>
  </div>
</div>
```

The **title is the link**. `glasshole`'s repo (`teamralon/glasshole`) is private, so its card links
to this site's own `/glasshole/` page rather than GitHub. Never repeat that same URL in
`card-meta` — that row is only for links that go somewhere new.
<!-- END PROJECTS BLOCK -->

## Content constraints

**No email addresses, phone numbers, street addresses, or other personal-identifying information
anywhere in `docs/`.** This is a standing requirement, not a one-time check. Verify before
committing:

```bash
grep -rn 'mailto:\|[A-Za-z0-9._%+-]\+@[A-Za-z0-9.-]\+\.[A-Za-z]\{2,\}' docs/
```

The only acceptable hits are a `users.noreply.github.com` alias.

**Don't add a `mailto:` link or publish an email address.** The contact form exists precisely so the
site never has to — for the website itself and for glasshole support and privacy questions. That's a
design decision, not an oversight to helpfully fix.

**Commit metadata is published data.** `git config user.email` should be a
`users.noreply.github.com` alias, set repo-locally (currently `andrewralon@users.noreply.github.com`).
Never run `git config --global` here — other repos may intentionally use a real address.

## Voice

Lowercase, plain-spoken, specific. No marketing register. If a sentence could appear on anyone's
site, it's wrong. Prefer a concrete detail over an adjective.
