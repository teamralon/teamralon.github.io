# teamralon.github.io

Org site for team ralon — two people making creative apps.

Live at **https://teamralon.github.io**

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
| `docs/glasshole/index.html` | glasshole app page |
| `docs/support/index.html` | support (currently glasshole's — linked from the App Store) |
| `docs/contact/index.html` | contact form — also the support channel for glasshole |
| `docs/privacy/index.html` | privacy page, covering both this website and the glasshole app |
| `docs/favicon.svg` | site mark (the team ralon "tr" logo) |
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
widget, and Web3Forms' own filtering. It's also the only support channel for the glasshole app —
its support and privacy pages link here instead of an email address.

The `access_key` in `docs/contact/index.html` is a **public identifier, not a secret** — it only
grants "send mail to the account owner," and Web3Forms' docs say not to hide it.

Because the form submits via `fetch` rather than a native POST, the code checks that hCaptcha has
been solved *before* posting. Removing that check produces a confusing server-side rejection.

## The glasshole app

`glasshole` (working title — the app will ship under a different name) is an ios app for planning a
stained glass project, developed in a separate private repo (`teamralon/glasshole`). It's still in
development, so its page here says so and has no download link.

The support and privacy URLs aren't arbitrary: `glasshole`'s `fastlane/Deliverfile` hardcodes
`https://teamralon.github.io/support` and `/privacy` as the App Store submission URLs. See
`CLAUDE.md` for what changes (and what must not) when the app ships or is renamed.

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
