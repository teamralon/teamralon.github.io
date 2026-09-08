# CLAUDE.md

## This repo has not been set up yet

It's a fresh copy of the **user site template** — a personal site for GitHub Pages that ships as a
working demo and gets personalized once.

**If the user hasn't run setup, offer it first.** Read `SETUP.md` and follow it from Phase 0. It's
also bound to `/setup-site`. Don't hand-edit `docs/` to personalize the site ad hoc — setup covers
Pages configuration, commit-email privacy, footer regeneration, and verification gates that are
easy to miss piecemeal.

After setup, this file is replaced by `template/CLAUDE.site.md`, which documents the finished site.

## Invariants that hold even mid-setup

**GitHub Pages serves from `/docs`, not the repo root.** Everything the live site needs is under
`docs/`; everything at the root is on GitHub but unreachable from the web. That's what keeps this
file off the public site, and why `/style.css` resolves — `/` means the Pages source root, which is
`docs/`. Don't move site content out of `docs/`, and don't link to root-level files from inside it.

**The repo must be named `<username>.github.io`.** Any other name makes it a project site at
`/reponame/` and breaks every root-relative path. If it's misnamed, the fix is renaming the repo,
never rewriting the paths to be relative.

**New pages get a clean URL.** A page at `/thing` is `docs/thing/index.html`, not `docs/thing.html`
— the directory-index behavior every static server applies. GitHub Pages has no `.html` stripping
the way Netlify and Vercel do. `docs/404.html` is the one exception: Pages requires that exact flat
filename at the served root.

**The footer is global state.** Every page's footer lists every page, with the current page marked
`<span class="here" aria-current="page">` instead of a link. Pages not themselves listed in the
footer — `404.html` and individual posts — carry no `here` at all.
Footer markup carries no whitespace between tags, because `.sep { margin: 0 8px }` supplies the
spacing and HTML whitespace-collapsing would add gaps on top of it. Adding a page means editing
every other page's footer.

**Script isolation is a factual claim.** `docs/privacy/index.html` asserts that no page loads a
third-party script except `/contact`, which loads hCaptcha. `contact/index.html` is the only file
with `<script>` tags. Adding a third-party script anywhere else without updating the privacy page
makes the site lie about itself.

**The hCaptcha guard is mandatory.** In `contact/index.html`, the `if (!captcha || !captcha.value)`
early-return before `fetch` must stay. The form submits via `fetch` rather than a native POST, and
Web3Forms rejects an unsolved captcha server-side with a confusing error. The `access_key` in that
file is a public identifier, not a secret — Web3Forms' docs say not to hide it. Don't redact it.

**Colours live in one place.** The `:root` block at the top of `docs/style.css` defines all nine.
Nothing below it hardcodes a hex value; keep it that way.

**Images are local, never hotlinked.** Cover art and photos are committed to `docs/`. Hotlinking
someone else's CDN makes every page load fire a third-party request — the same category of thing
the privacy page says doesn't happen outside `/contact`.

## Privacy posture

This template deliberately publishes as little about its owner as possible, and that survives
setup:

- **Don't add a `mailto:` or an email address to any page.** The contact form exists precisely so
  the site never has to publish one. This is a design decision, not an oversight to fix.
- **Don't add phone numbers, street addresses, employers, or precise locations** unless the user
  explicitly asks — and say once that the page is public and scraped.
- **Commit metadata is published data.** `git config user.email` should be a
  `users.noreply.github.com` alias, set repo-locally (never `--global`).
- **The PII sweep is a standing check**, not a one-time setup step:

  ```bash
  grep -rn 'mailto:\|[A-Za-z0-9._%+-]\+@[A-Za-z0-9.-]\+\.[A-Za-z]\{2,\}' docs/
  ```

  The only acceptable hits are a no-reply alias.

## Local preview

```bash
cd docs && python3 -m http.server 8000   # http://localhost:8000
```

Must run from inside `docs/`. Serving from the repo root resolves paths differently than production
and hides the root/docs split entirely.

## Deploy

Push to `main`. Pages serves `/docs` from that branch; changes are live in about 30 seconds. There
is no CI, no build step, and no deploy command — **the commit is the deploy**.

## Voice

Lowercase, plain-spoken, specific. No marketing register. If a sentence could appear on anyone's
site, it's wrong.
