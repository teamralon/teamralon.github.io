<!-- Installed as the repo-root README.md during SETUP.md Phase 6.
     Fill every {{TOKEN}}, trim the file table to what actually exists, and delete this comment. -->

# {{USERNAME}}.github.io

Personal site for {{NAME}} — {{TAGLINE}}.

Live at **https://{{USERNAME}}.github.io**

Hand-written static HTML and CSS. No build step, no dependencies, no framework, no analytics.

## Structure

GitHub Pages serves from **`/docs`**, not the repo root. Everything the live site needs is in
`docs/`; everything at the root is on GitHub but unreachable from the web. That's why `/style.css`
and `/favicon.svg` resolve — `/` means the Pages source root, which is `docs/`. `.nojekyll` stops
Pages from running the files through Jekyll.

| file | what it is |
|---|---|
| `docs/index.html` | home page |
| `docs/style.css` | the whole stylesheet — all colours live in the `:root` block at the top |
| `docs/404.html` | not-found page (must stay flat at the served root; Pages requires that name) |
| `docs/contact/index.html` | contact form |
| `docs/privacy/index.html` | privacy page |
| `docs/favicon.svg` | site mark |
| `docs/banner.svg` | hero band under the tagline |

Every other page is a directory with an `index.html`, which is what gives it a clean URL —
`/contact`, not `/contact.html`.

## Local preview

```bash
cd docs && python3 -m http.server 8000   # http://localhost:8000
```

Run it from inside `docs/`. Serving from the repo root resolves paths differently than production.

## Deploy

Push to `main`. Changes are live in about 30 seconds. There's no CI and no build step — the commit
is the deploy.

## Contact form

Handled by [Web3Forms](https://web3forms.com), which relays messages without the site having to
publish an email address. Three layers of spam protection: a hidden honeypot field, an hCaptcha
widget, and Web3Forms' own filtering.

The `access_key` in `docs/contact/index.html` is a **public identifier, not a secret** — it only
grants "send mail to the account owner," and Web3Forms' docs say not to hide it.

Because the form submits via `fetch` rather than a native POST, the code checks that hCaptcha has
been solved *before* posting. Removing that check produces a confusing server-side rejection.

## Editing

Colours: change the nine values in the `:root` block at the top of `docs/style.css`. Nothing below
it hardcodes a hex.

Adding a page: create `docs/<name>/index.html`, copy the head and header blocks from an existing
page, and update the footer on **every** page so it lists the new one — exactly one entry per page
is `<span class="here">` instead of a link.

`CLAUDE.md` documents the markup patterns and the rules that aren't obvious from reading the files.
With [Claude Code](https://claude.com/claude-code), `/add-item` and `/new-page` handle the repetitive
parts.

---

Built from [andrewralon/user-site-template](https://github.com/andrewralon/user-site-template).
