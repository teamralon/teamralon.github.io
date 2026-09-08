# PATTERNS.md — every markup pattern in the template

Reference for `SETUP.md` and for anyone editing by hand. Copy these exactly rather than inventing
variants; the whole site is four page shapes and six component patterns.

Deleted during Phase 6 — the patterns for whatever the user kept get copied into their `CLAUDE.md`.

---

## Page shapes

### Head block

Every page. Only `/` and long-lived pages need the `og:` tags; utility pages can skip them.

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>page — name</title>
  <meta name="description" content="one sentence, under 160 characters">
  <meta property="og:title" content="page — name">
  <meta property="og:description" content="one sentence">
  <meta property="og:url" content="https://username.github.io/page">
  <meta property="og:type" content="website">
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="/style.css">
</head>
```

The title appears in four places across a page — `<title>`, `og:title`, the `<h1>`, and the footer.
When something is renamed, all four move together.

### Header — two variants

Home page. The name is **not** a link, because you're already there:

```html
<h1><img src="/favicon.svg" class="mark" alt="">name</h1>
<p class="tagline">tagline</p>
<img class="banner" src="/banner.svg" width="375" height="80" alt="">
```

Every other page. The name **is** a link home, `.meta` replaces `.tagline`, no banner:

```html
<h1><img src="/favicon.svg" class="mark" alt=""><a href="/">name</a></h1>
<p class="meta">page name</p>
```

`.meta` can carry a second fact, separated by a spaced middot:

```html
<p class="meta">privacy &nbsp;·&nbsp; effective august 22, 2026</p>
```

### Footer

Identical on every page except for which entry is `.here`.

```html
<footer>
  &copy;2026 name<span class="sep">·</span><span class="here" aria-current="page">home</span><span class="sep">·</span><a href="/contact">contact</a><span class="sep">·</span><a href="/privacy">privacy</a>
</footer>
```

Three rules:
1. It lists **every page that exists**. Adding a page means editing every other page's footer.
2. On each page, the entry for that page is `<span class="here" aria-current="page">`, rendered as
   plain text rather than a link. Pages not themselves listed in the footer — `404.html` and
   individual posts — have none, since they aren't any of the entries.
3. **No whitespace between tags.** `.sep { margin: 0 8px }` carries the spacing itself; HTML
   whitespace-collapsing would add gaps on top of it.

### Body structure

Flat. No `<main>`, no `<section>`, no `<nav>` — `<h2>` does the sectioning, and content is a direct
child of `<body>`. Homepage sections are wrapped in comment markers so they can be found and removed
cleanly:

```html
<!-- section: projects -->
…
<!-- /section: projects -->
```

---

## Components

### Project card

Grid of `.project-card` inside `.project-grid`. The grid reflows on its own — no breakpoint needed.

```html
<div class="project-card">
  <h3><a href="https://github.com/user/repo">project name</a></h3>
  <p>one or two sentences on what it does and who it's for.</p>
  <div class="card-meta">
    <a href="https://example.com">docs</a>
    <span class="tag">python</span>
  </div>
</div>
```

The **title is the link**. Never repeat that same URL down in `card-meta` — that row is only for
links that go somewhere new. The minimal card is the same block with no `<a>` in `card-meta`:

```html
<div class="card-meta"><span class="tag">c#</span></div>
```

### Release card

`.release-card` inside `.release-list`. Cover art beside a title — works for music, podcasts, video,
or books.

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

Inverse of the project card: the **title is plain text**, and the single link in `card-meta` is the
only clickable thing. One link per release, not one per platform — platform links go in a single
line above the list instead.

Cover art is **downloaded and committed to `docs/`**, resized to 160×160. Never hotlink a CDN: it
would fire a third-party request on every page load, which is exactly what the privacy page says
doesn't happen outside `/contact`.

### Post list

```html
<ul class="post-list">
  <li><span class="post-date">2026-08-01</span><a href="/writing/slug">post title</a></li>
</ul>
```

Newest first. Dates are ISO on the list, prose on the post itself (`august 1, 2026`).

### Gallery

```html
<div class="gallery-grid">
  <img src="/photo-one.jpg" alt="what it shows">
  <img src="/photo-two.jpg" alt="what it shows">
</div>
```

Thumbnails are cropped square by CSS (`aspect-ratio` + `object-fit: cover`), so source images don't
need to be square. Give each a real `alt` — these are content, unlike the decorative `alt=""` on the
mark and banner.

### Resume entry

```html
<div class="entry">
  <h3>job title <span class="tag">company</span></h3>
  <p class="entry-meta">2024 — present</p>
  <p>what you were responsible for and what changed because you were there.</p>
</div>
```

### Inline link row

For platform links, social profiles, anything that's just a list of destinations. The separators are
literal `&middot;` here, unlike `card-meta` where CSS generates them:

```html
<p><a href="https://github.com/user">github</a>
  &middot; <a href="https://example.com">mastodon</a>
  &middot; <a href="https://example.com">linkedin</a></p>
```

---

## The two separator mechanisms

Easy to confuse, deliberately different:

**`card-meta` generates middots in CSS.** Items are just children; the first gets no separator:

```css
.card-meta > * + *::before { content: "\00b7"; color: var(--dim); margin-right: 10px; }
```

Add or remove a child and the separators stay correct on their own.

**The footer uses real elements**, because the spacing belongs to the separator itself:

```css
footer .sep { margin: 0 8px; }
```

That's why footer markup can't have whitespace between tags — the margin would stack on top of a
collapsed space.

---

## Colour

Every colour is defined once, in the `:root` block at the top of `docs/style.css`. Nothing below it
hardcodes a hex value, and nothing should.

| token | role |
|---|---|
| `--bg` | page background |
| `--fg` | body text |
| `--fg-bright` | headings, `<strong>` |
| `--surface` | cards, inputs, buttons, inline code |
| `--border` | all borders and rules |
| `--border-focus` | input focus ring |
| `--dim` | footer, labels, generated middots |
| `--accent` | links, buttons, success — the signature colour |
| `--accent-2` | tags, inline code, errors — used sparingly |

Retheming is one edit to that block. `favicon.svg` and `banner.svg` carry their own copies of these
values, so change them to match.

---

## Type and layout

One font stack — `'SF Mono', 'Menlo', 'Consolas', monospace` — inherited everywhere, including
inputs and buttons. Sizes: body 13px/1.7, h1 28px, h2 17px, h3 14px, everything secondary 12px.

The entire page shell is `max-width: 680px; margin: 0 auto; padding: 28px 24px` on `body`. There are
**no `@media` queries** and none are needed: `max-width` handles the page, `auto-fit/minmax` handles
the grids, `flex-wrap` handles the meta rows, and images are `max-width: 100%`.

All copy is lowercase **by convention in the HTML**, not by `text-transform` — so a proper noun that
needs a capital can have one.
