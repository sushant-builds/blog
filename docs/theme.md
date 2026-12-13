# theme.md

The single source of truth for **blogs.sushanttiwari.dev**.

Read this before writing or editing any page. If a page and this file disagree,
this file wins. If a change to the theme is ever needed, change this file and
`theme.css` in the same commit — never one without the other.

---

## 1. Concept

A page from a typewriter, on warm paper.

Quiet, undecorated, one thing at a time. The words are the design. There is no
chrome: no navigation bar, no footer, no logo, no avatar, no buttons, no cards,
no icons, no shadows, no rounded corners, no hover animations. If something on a
page is not text, it needs a reason to exist.

## 2. Hard rules

- **No JavaScript.** Not for analytics, not for search, not for a theme toggle.
- **No external assets** except Google Fonts (`Special Elite`) and `/theme.css`.
  No CDN scripts, no CSS frameworks, no image CDNs, no icon sets.
- **Self-contained pages.** One HTML file per page, plus `/theme.css`. No build
  step, no generator, no CI. A page opened from disk should still look right.
- **Every page works** with JS disabled, on a 320px screen, and without a
  network connection to anything except Google Fonts.
- **Text is the interface.** Links are underlined words. Nothing else is
  clickable, and nothing needs to look clickable.
- **No dark mode.** Paper stays paper. `color-scheme: light` is declared
  deliberately on every page.
- **One idea per page.** The placeholder says one thing. A post says one thing.
- Do not add a second typeface. Body, headings, and prose are all Special Elite.
  Code is the only exception (`Courier New`).

## 3. Tokens

Defined once in `theme.css`:

| Token | Value | Used for |
|---|---|---|
| `--paper` | `#f1e6d2` | page background |
| `--paper-highlight` | `rgba(255,251,242,.5)` | pale centre of the paper |
| `--paper-edge` | `rgba(112,80,38,.16)` | aged edges |
| `--ink` | `#322c25` | all body text (≈13:1 on paper, far above AA) |
| `--ink-soft` | `rgba(50,44,37,.62)` | dates, captions, emphasis, quotes |
| `--rule` | `rgba(50,44,37,.2)` | horizontal rules, blockquote edge |
| `--wash` | `rgba(50,44,37,.05)` | code block background |
| `--font` | `"Special Elite", "Courier New", Courier, monospace` | everything |
| `--font-code` | `"Courier New", Courier, monospace` | code only |
| `--measure` | `34rem` | prose column width |

Do not introduce new colours. If a new surface is needed, derive it from
`--ink` with a low alpha, the way `--rule` and `--wash` are derived.

## 4. Paper

The background is a pale centre, aged edges, and a fine fibre, generated in CSS
with no image request:

```css
background-color: var(--paper);
background-image:
  radial-gradient(
    ellipse 120% 100% at 50% 42%,
    var(--paper-highlight) 0%,
    rgba(255, 251, 242, 0) 48%,
    var(--paper-edge) 100%
  ),
  var(--noise);
```

`--noise` is an inline `feTurbulence` SVG at `opacity: 0.055`. It must stay this
subtle — if the grain becomes visible as a pattern, lower the opacity rather
than removing the texture.

## 5. Type

| Role | Size | Line-height | Notes |
|---|---|---|---|
| Placeholder line | `clamp(1.15rem, 2.4vw, 1.55rem)` | 1.7 | `max-width: 26ch`, centred |
| Post title (`h1`) | `clamp(1.4rem, 3vw, 1.85rem)` | 1.4 | weight 400 |
| Post body | `clamp(1.02rem, 1.35vw, 1.18rem)` | 1.78 | `--measure` |
| Date / caption | `0.78em` | — | `--ink-soft`, letter-spaced |
| Code | `0.88em` | 1.6 | Courier New |

- **Never** rely on bold or italic. Special Elite ships one weight; browsers fake
  the rest and it looks broken. Use `<strong>` (renders as an underline) or
  `<em>` (renders in `--ink-soft`) and prefer rewording over emphasis.
- Ink bleed is one `text-shadow`: `0 0 0.6px rgba(50,44,37,.55)`. Keep it to
  headings and the placeholder line only.
- Prose measure stays at `34rem`; do not let a post go full width.

## 6. Layouts

Three layouts exist. Nothing else should be invented without updating this file.

### A. Placeholder — `body.placeholder`

One sentence, dead centre, nothing else. Used by `index.html` until there is
something to list.

```html
<body class="placeholder">
  <p>will write a new one soon...</p>
</body>
```

### B. Post — `article.post`

Title, date, prose. No back-link, no tags, no sidebar, no share buttons.

```html
<body>
  <article class="post">
    <h1>Title in sentence case</h1>
    <time class="date" datetime="2026-12-13">13 December 2026</time>
    <p>First paragraph.</p>
  </article>
</body>
```

Dates are written `13 December 2026` — day, month spelled out, year. No
`th`/`st`/`nd`.

### C. Index — `section.index`

Replaces the placeholder once there is at least one post. Newest first. Each
entry is a link and a date.

```html
<body>
  <section class="index">
    <h1>writing</h1>
    <ul>
      <li>
        <a href="/posts/first-post/">Title in sentence case</a>
        <time datetime="2026-12-13">13 December 2026</time>
      </li>
    </ul>
  </section>
</body>
```

## 7. Components

- **Links:** underlined, `1px`, offset `0.18em`, `--ink` on hover. Always
  inherit colour. Never add colour to a link.
- **Blockquote:** left rule `1px --rule`, indented, text in `--ink-soft`.
- **Horizontal rule:** `3rem` wide, centred, `1px --rule`. Use it as a pause,
  not a divider between every section.
- **Code:** inline code gets `--wash` background and `0.1em/0.35em` padding.
  Blocks can scroll horizontally; never wrap code.
- **Images:** block, max-width 100%, centred. Keep them sparing and quiet;
  a `figcaption` in `--ink-soft` is expected.
- **Lists:** bullets are fine, indented `1.4em`, `0.5em` between items.

## 8. Motion and accessibility

- The only animation is `settle` — a 1.4s fade-and-unblur on the placeholder
  line, as if the page just took a breath. It is disabled under
  `prefers-reduced-motion: reduce`.
- No transitions on hover anywhere. Hover is a colour change at most.
- Focus is visible: `2px` outline at `3px` offset.
- Keep the ink-on-paper contrast (`--ink` on `--paper`). Never use `--ink-soft`
  for body text — it is for metadata only.
- Every page has `<html lang="en">`, a real `<title>`, and a
  `<meta name="description">`.

## 9. Voice

Plain, lowercase, unhurried. Write like a note left on a desk.

- Sentence case in titles. No Title Case, no ALL CAPS.
- No emoji, no exclamation marks, no bullet-point marketing.
- Short paragraphs. One idea each.
- The ellipsis in the placeholder (`...`) is three periods, never `…`.
- Never explain the design of the page inside the page.

## 10. Files and URLs

```
/
├── index.html          # placeholder now, index list later
├── theme.css           # all styles, shared by every page
├── .nojekyll           # keep Pages from running Jekyll
├── CNAME               # blogs.sushanttiwari.dev (do not edit)
├── docs/
│   └── theme.md        # this file — documentation, never linked from a page
└── posts/
    └── <slug>/
        └── index.html  # /posts/<slug>/
```

`docs/theme.md` is served at `/docs/theme.md` because Pages publishes the whole
branch, but no page links to it. It is documentation, not content: keep it out of
navigation, out of `index.html`, and out of any future sitemap.

- Post slug: lowercase, hyphens, no dates in the slug.
- Post URL: `https://blogs.sushanttiwari.dev/posts/<slug>/`
- Link stylesheets and theme assets with absolute paths (`/theme.css`) so pages
  work at any depth.
- Never edit `CNAME`. GitHub manages it and a wrong value breaks the domain.

## 11. Publishing checklist

Follow in order for every new post:

1. Write `posts/<slug>/index.html` from layout **B**. Copy the head verbatim from
   an existing page; change only `<title>`, `description`, `<h1>`, and the date.
2. Add the post to the index list (layout **C**) if `index.html` has moved past
   the placeholder.
3. Check it locally before pushing:
   - `python3 -m http.server 8765` in the repo root, then open
     `http://127.0.0.1:8765/` — confirm paper, type, centring.
   - Narrow the window to ~320px wide and confirm nothing overflows.
4. Commit and push to `main`:
   `git add -A && git commit -m "Add <slug>" && git push`
5. Confirm the build:
   `gh api repos/sushant-builds/blog/pages/builds/latest --jq .status` → `built`
6. Confirm the live page:
   `curl -sI https://blogs.sushanttiwari.dev/posts/<slug>/ | head -1` → `200`

## 12. Changing the theme

Intentional changes are welcome; silent drift is not. To change anything visual:

1. Edit `theme.css`.
2. Update the token table and the affected section here, in the same commit.
3. Re-check the placeholder and one post at 320px and 1280px.
4. Commit as `Theme: <what changed>`.

If a page ever needs a style that `theme.css` does not have, add it to
`theme.css` as a named block — never as an inline `<style>` in the page. The only
permitted inline style is the one-line `html { background: #f1e6d2 }` flash
guard, which duplicates `--paper` on purpose.
