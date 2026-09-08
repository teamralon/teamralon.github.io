# SETUP.md — the guided walkthrough

**Audience: Claude.** This is the procedure behind `/setup-site`. Follow the phases in order. Each
phase has a gate; don't advance past a failed gate.

The repo ships as a **complete working demo site**. Your job is to *subtract and personalize*, not
to build from scratch. Deleting known blocks and editing known strings is far more reliable than
generating markup — prefer it every time.

**Tone for everything you write into the site:** lowercase, plain-spoken, specific. No marketing
voice, no "passionate about leveraging." If a sentence could appear on anyone's site, it's wrong.

---

## Phase 0 · Preflight

A hard gate. Nothing below runs until this passes.

```bash
gh auth status
gh api user --jq '{login, name, bio, blog}'
git remote -v
git status --porcelain
basename "$PWD"
```

**Check the repo name.** The directory (and the GitHub repo) must be exactly `<login>.github.io`.
If it isn't, **stop and tell the user**, because everything downstream depends on it:

> A repo named anything else becomes a *project site* at `username.github.io/reponame/`, and every
> root-relative path in this template (`/style.css`, `/favicon.svg`, `/contact`) breaks. Rename it
> at Settings → General → Repository name, then `git remote set-url origin <new-url>` and re-run.

Do not offer to "work around it" by rewriting paths to be relative. The user asked for a user site;
renaming is thirty seconds and the correct fix.

**Gate:** `gh` authenticated · repo named `<login>.github.io` · `origin` set · tree clean.

---

## Phase 0b · Commit email privacy

**This runs before any commit exists.** A pushed commit's author email is permanent in practice —
history rewriting doesn't reliably remove it from forks, caches, or the API. Fixing it afterwards
is not really fixing it.

```bash
git config user.email
```

If it already ends in `users.noreply.github.com`, say nothing and move on.

Otherwise, tell the user what's at stake in one or two sentences — a public repo publishes the
author email on every commit, and scrapers harvest it — then get the alias:

```bash
gh api user/emails --jq '.[] | select(.visibility=="private") | .email'
```

That call needs the `user:email` scope. If it fails or returns nothing, don't guess the alias from
their user ID — send them to **Settings → Emails → Keep my email addresses private**, which
displays the exact `ID+username@users.noreply.github.com` value, and ask them to paste it.

Set it **for this repo only**:

```bash
git config user.email '<alias>'   # note: no --global
```

Never use `--global` here. Other repos may intentionally use a real address — some organizations
require it for commit signing or CLA matching — and silently changing the user's global git
identity is not yours to do.

Then recommend **Settings → Emails → Block command line pushes that expose my email**. That's the
durable protection; this repo-local config only fixes this one repo.

If commits with a real address already exist and were pushed, say so plainly: they're effectively
permanent, and the practical response is to get it right going forward rather than attempt a
history rewrite.

**Gate:** `git config user.email` resolves to a no-reply alias, or the user explicitly declined
after being told the consequence.

---

## Phase 1 · Turn on Pages (the early win)

Do this **before** any content work. It proves the `/docs` wiring end-to-end, so a misconfiguration
surfaces now rather than after the interview. It's also the moment the user sees their site exists.

```bash
GH_USER=$(gh api user --jq .login)   # not $USER — that is the local shell account, not the github login
REPO="$GH_USER/$GH_USER.github.io"

# create the pages site; 409 means it already exists, which is fine
gh api -X POST "repos/$REPO/pages" \
  -f 'source[branch]=main' -f 'source[path]=/docs' 2>/dev/null \
  || gh api -X PUT "repos/$REPO/pages" \
       -f 'source[branch]=main' -f 'source[path]=/docs'

gh api "repos/$REPO/pages" --jq '.source, .html_url'
```

`source.path` **must** read `/docs`. If GitHub auto-enabled Pages at the repo root earlier, the
`PUT` above is what corrects it — verify, don't assume.

If `gh` can't do it (missing scope, permissions), fall back to instructions: **Settings → Pages →
Source: Deploy from a branch → Branch `main` → Folder `/docs` → Save**.

The first build takes a minute. Poll rather than sleeping blindly:

```bash
for i in $(seq 1 20); do
  code=$(curl -o /dev/null -sw '%{http_code}' "https://$GH_USER.github.io/")
  [ "$code" = "200" ] && echo "live" && break
  echo "waiting ($code)"; sleep 15
done
```

**Then tell the user their site is live and give them the URL.** Say plainly that it's a
placeholder right now and they're about to personalize it. Don't skip this — it's the motivating
moment of the whole setup, and it's the difference between "I'm answering questions on faith" and
"I'm editing something real."

**Gate:** `source.path` is `/docs` and the URL returns 200.

---

## Phase 2 · Gather (no questions yet)

Collect everything you can before spending any of the user's attention.

```bash
gh api user --jq '{login, name, bio, blog}'

gh repo list "$GH_USER" --limit 100 --json \
  name,description,primaryLanguage,url,homepageUrl,stargazerCount,updatedAt,isFork,isArchived,isPrivate

gh api "repos/$GH_USER/$GH_USER" --jq .name 2>/dev/null   # profile readme repo, if any
```

**Read only `login`, `name`, `bio`, and `blog` from the profile.** The API also returns `email`,
`location`, `company`, and `twitter_username` — do not read them and do not use them. `gh api
user/emails` is for the Phase 0b alias lookup only; it is never site content. This is a stated
property of the template, not a preference.

If a profile README exists at `<user>/<user>`, read it — it's usually the best existing summary of
how the person describes themselves, and their tagline is often already in it.

**Draft the projects section.** Filter out forks, archived, and private repos. Rank by stars, then
recent activity. Take up to six. For each, draft a card from the repo's real name, description, and
primary language, and use `homepageUrl` as a second `card-meta` link when it exists.

Repo descriptions are often terse or absent. Rewrite them into the site's voice — a concrete
sentence about what the thing does and who it's for. Don't paste an empty description and don't
invent capabilities the repo doesn't have; if you can't tell what a repo does, look at its README
before guessing.

---

## Phase 3 · Interview

Use `AskUserQuestion`. Roughly four calls. Pre-fill every answer from Phase 2 so the common case is
confirming, not typing.

**1 · Identity.** Display name and tagline.
- Offer the profile `name`, the `login`, and a lowercase variant as options.
- Draft two or three tagline candidates from the bio/README rather than asking cold. A tagline is
  short and concrete: what you make, or what you're about. Not a job title.
- **Ask for nothing else about the person.** No email, phone, address, employer, school, or
  location. If the user volunteers one, put it only where they explicitly direct, and mention once
  that the page is public and scraped.

**2 · Homepage sections** (multi-select): `projects` · `writing` · `releases` · `gallery` ·
`elsewhere`. Default to projects + elsewhere. Describe what each looks like — the user has the demo
open and can see them.

**3 · Pages** (multi-select): `contact` · `privacy` · `writing` · `now` · `uses` · `resume`.
Default to contact + privacy. Note two dependencies:
- Keeping the `writing` *section* without the `writing` *page* leaves "all posts" dangling — keep
  both or neither.
- `privacy` describes the contact form. Keeping `contact` without `privacy` is allowed but you'll
  need to move the data-handling sentences somewhere.

**4 · Look.** Accent colour (green `#4ec94e` default, plus blue `#4477bb`, ochre `#bb9933`, orange
`#ff6a00`, magenta `#c94ec9`), and whether to keep the banner under the tagline.

**Then confirm the drafted project cards** before writing anything — show the list, let the user
drop, reorder, or reword. This is the content they'll care most about.

If `contact` was kept, ask for a Web3Forms access key now, pointing at
**https://web3forms.com** (free, no account — the key is emailed). State plainly that it's a public
identifier and not a secret; Web3Forms' own docs say not to hide it. If the user would rather skip
it, **delete the contact page** instead of shipping a form that fails silently.

---

## Phase 4 · Build

Personalize what's kept, delete what isn't. Work through `docs/` file by file.

### Global replacements

Across every remaining file in `docs/`:

| placeholder | becomes |
|---|---|
| `your name` | the display name |
| `your tagline here` | the tagline |
| `yourusername` | the GitHub login |
| `YOUR-WEB3FORMS-ACCESS-KEY` | the access key |
| `2026` (in `&copy;`) | the current year |
| `august 22, 2026` (privacy) | today's date |
| `august 2026` (now page) | the current month |

`your name` also appears inside `<title>`, `<meta name="description">`, `og:title`, and
`og:description` — those are easy to miss and they're what shows up in search results and link
previews. Sweep for the literal strings rather than editing from memory.

### Deleting homepage sections

Each is wrapped in markers — delete the markers along with the content:

```html
<!-- section: projects -->  …  <!-- /section: projects -->
```

### Deleting pages

`rm -rf` the directory. Then find what it orphaned: the `writing` page owns
`writing/example-post/`; dropping `releases` and `gallery` orphans `placeholder.svg`;
dropping the banner orphans `banner.svg`. Leave no unreferenced files behind.

### Three things that are easy to get wrong

**1 · The footer is global state.** Every surviving page's footer must list exactly the pages that
still exist. On each page, the entry for that page is `<span class="here" aria-current="page">` and
the rest are `<a>`. Pages that aren't themselves listed in the footer — `404.html` and individual
posts — get **no** `here` at all, since they aren't any of the entries. Write footer markup with **no whitespace between tags**: `.sep { margin: 0 8px }` supplies the
spacing, and HTML whitespace-collapsing would otherwise add gaps the CSS didn't intend.

**2 · The privacy page makes a factual claim.** It asserts that no page loads a third-party script
except `/contact`. If `/contact` was dropped, that sentence and the whole "contact & anti-spam"
section are now false — rewrite them, don't leave them standing. Same rule applies forever: adding
a third-party script anywhere means updating that page in the same change.

**3 · The hCaptcha guard is load-bearing.** In `contact/index.html`, the
`if (!captcha || !captcha.value)` early-return before `fetch` is mandatory. Because the form submits
via `fetch` rather than a native POST, Web3Forms rejects an unsolved captcha server-side with a
confusing error. Don't remove or "simplify" it.

### Accent colour

One edit, in the `:root` block at the top of `docs/style.css`. Nothing below that block hardcodes a
colour. If the user picked a non-green accent, also update the glyph colour in `favicon.svg` and the
stroke colours in `banner.svg` so the assets match.

### Favicon

The mark is a placeholder `~`. Offer to swap in the user's initial — a one-character edit to the
`<text>` element in `favicon.svg`.

---

## Phase 5 · Verify

All of this before committing.

```bash
# 1. no placeholder text survives
grep -rn 'your name\|your tagline here\|yourusername\|YOUR-WEB3FORMS-ACCESS-KEY\|project one\|example post\|placeholder' docs/

# 2. no template tokens leaked into served files
grep -rn '{{' docs/

# 3. PII sweep — a standing rule for this repo, not just setup
grep -rn 'mailto:\|[A-Za-z0-9._%+-]\+@[A-Za-z0-9.-]\+\.[A-Za-z]\{2,\}' docs/

# 4. commit identity is still the alias
git config user.email
```

Sweep 3's only acceptable hits are a `users.noreply.github.com` alias. The Web3Forms `access_key`
is a UUID, not an address, so it won't match. Any real address is a stop-and-ask.

**Link integrity** — every internal href must resolve to a real file:

```bash
cd docs && grep -rho 'href="/[^"]*"\|src="/[^"]*"' --include='*.html' . \
  | sed 's/.*="//;s/"$//' | sort -u | while read -r p; do
      case "$p" in
        /) t="index.html" ;;
        */) t="${p#/}index.html" ;;
        *.css|*.svg|*.png|*.jpg|*.html) t="${p#/}" ;;
        *) t="${p#/}/index.html" ;;
      esac
      [ -f "$t" ] || echo "BROKEN: $p -> $t"
    done; cd ..
```

**Look at it.** `cd docs && python3 -m http.server 8000`, and offer the user the URL. Serving from
inside `docs/` is required — serving from the repo root resolves paths differently than production
and hides the split entirely.

**Then commit, push, and verify production:**

```bash
git add -A && git commit -m "set up personal site"
git push -u origin main
sleep 30
curl -o /dev/null -sw 'home:    %{http_code}\n' "https://$GH_USER.github.io/"
curl -o /dev/null -sw 'CLAUDE:  %{http_code}\n' "https://$GH_USER.github.io/CLAUDE.md"
curl -o /dev/null -sw '404:     %{http_code}\n' "https://$GH_USER.github.io/nope/deeper"
```

Expect `200`, `404`, `404`. **`CLAUDE.md` returning 200 means Pages is serving the repo root, not
`/docs`** — go back to Phase 1 and fix `source[path]`. This is the check that actually proves the
split survived publishing.

---

## Phase 6 · Clean up after yourself

The finished repo should look hand-built, not template-derived.

1. Fill the `{{TOKENS}}` in `template/CLAUDE.site.md` and `template/README.site.md`, then install
   them as `CLAUDE.md` and `README.md` at the repo root, replacing what's there.
   - `CLAUDE.site.md` carries every markup pattern inline, so deleting `template/PATTERNS.md` loses
     nothing. Copy across only the patterns for sections the user actually kept.
2. Delete: `SETUP.md`, `template/`, `.claude/commands/setup-site.md`.
3. Keep: `.claude/commands/add-item.md`, `.claude/commands/new-page.md`, `.claude/settings.json`,
   `.gitignore`.
4. `LICENSE` is the template's MIT license and still names the template's author. Ask whether to
   reissue it in the user's name (their site content is theirs) or delete it — don't silently leave
   someone else's copyright line in their personal repo.
5. Commit and push.

```bash
git add -A && git commit -m "remove setup scaffolding"
git push
```

Then hand the user:
- their live URL,
- the local preview command,
- `/add-item` and `/new-page`,
- and the fact that pushing to `main` *is* the deploy — about 30 seconds.
