# Project instructions — nekarantanis.co.uk

Personal portfolio and blog site for N. E. Karantanis, PhD. Static site built with **Jekyll 4**, hosted on **GitHub Pages** at **https://nekarantanis.co.uk** (custom domain via `CNAME`). Content is edited through **Decap CMS** at `/admin`.

## The authoritative documentation

`docs/` is a complete internal documentation site rendered as part of this site. **Read it before making changes** — it is the source of truth:

- `docs/index.md` — site overview and architecture
- `docs/design-system.md` — colors, typography, buttons, reveal utilities
- `docs/sections-components.md` — backgrounds, blobs, wave dividers, cards, layouts
- `docs/javascript.md` — every behavior in `js/site.js`
- `docs/cms-guide.md` — Decap CMS fields and workflow
- `docs/reference.md` — complete file-by-file map of the repo

If a change alters behavior documented there, update the relevant doc page in the same change.

## Repository layout

| Area | Path |
|---|---|
| Pages | `index.html`, `About.html`, `Blog.html`, `Publications.html`, `Contact.html`, `Privacy.html` |
| Blog posts | `_posts/*.md` (permalink `/blog/:slug.html` — no date in the URL) |
| Publications | `_publications/*.md` (permalink `/publications/:slug.html`) |
| Career history | `_data/roles.yml` (companies, each with nested positions) |
| Layouts | `_layouts/default.html`, `post.html`, `publication.html`, `docs.html` |
| Partials | `_includes/` (nav, footer, `post-icon.html`, `cusdis.html`, `contour-lines.html`, …) |
| Theme CSS | `css/custom.css` (the entire hand-written theme) |
| Theme JS | `js/site.js` (all animated/interactive behavior) |
| CMS | `admin/config.yml`, `admin/index.html`, `admin/icon-picker.js`, `admin/preview.js` |
| Media | `uploads/` (posts/, publications/, logos/ subfolders via per-field CMS overrides) |
| Staging copies | `Markdown Articles/` mirrors `_posts/` and `_publications/` as plain files |

## Build, run, deploy

- **No build tooling beyond Jekyll.** No npm for the front end; `css/custom.css` and `js/site.js` are hand-written and loaded directly.
- Local preview: `bundle exec jekyll serve` (Gemfile: jekyll ~4.4, webrick, jekyll-feed, jekyll-sitemap).
- CMS local testing: `npx decap-server` with `local_backend.url` (`http://localhost:8082/api/v1` in `admin/config.yml`).
- **Deploy = push to `main`.** `.github/workflows/jekyll.yml` builds (Ruby 3.3) and publishes to GitHub Pages. There is no other deploy step, so anything merged to `main` goes live immediately.

## Hard rules

1. **Pin Decap CMS at `3.14.1`** in `admin/index.html`. 3.15.0 crashes on save under this config's `editorial_workflow` mode. Do not switch to a floating range.
2. **Icons live in two places.** `_includes/post-icon.html` and `admin/icon-picker.js` hardcode the same key → SVG mapping. Add a new icon to **both**, or the CMS widget and the site will disagree.
3. **Colors come from CSS custom properties** (`--nk-c0` … `--nk-c4`, plus gold) defined in `css/custom.css`. Build new components as utility classes on those variables; don't hardcode colors.
4. **Keep `admin/config.yml` in sync with front matter.** Any new content field must be added to both the CMS collection config and the layout/include that renders it. Post categories should reuse the existing fixed list in the config.
5. **No secrets in this repo.** The Decap OAuth client secret lives in the `decap-cms-auth` Cloudflare Worker (github.com/Eneekay/decap-cms-auth) as a dashboard env var; the Umami API key lives in the separate `umami-pageviews-proxy` Worker. Client-side JS must only ever talk to those Workers' endpoints.
6. **Respect `prefers-reduced-motion`.** All new JS animations go in `js/site.js` gated on that media query and `IntersectionObserver`, matching the existing patterns documented in `docs/javascript.md`.
7. Don't rename existing post/publication files casually — filenames are the live URLs (a few older posts have hand-picked slugs that don't match their titles; renaming changes live URLs and breaks inbound links).

## External services (not in this repo)

- **decap-cms-auth** Cloudflare Worker — relays GitHub OAuth for Decap login (`backend.base_url` in `admin/config.yml`).
- **umami-pageviews-proxy** Worker — read counts; enabled by setting `site.pageviews.worker_url` in `_config.yml` (currently empty, so the "Reads" element is absent).
- **Umami** analytics (site-wide tag in `_layouts/default.html`), **Cusdis** comments (`_includes/cusdis.html`, posts + publications, gated on `site.cusdis.app_id`), **Formspree** (contact form).

## Content conventions

- Posts: front matter `title`, `date` (YYYY-MM-DD), `featured`, `category`, `icon`, `summary` (card only), `tags`, optional `image`/`image_alt`/`image_caption`, body. First paragraph renders as the lede; a `>` blockquote becomes the pull-quote (typewriter effect on the live page).
- Publications: front matter per `docs/cms-guide.md` (`year`, `authors_display`, `authors_list`, `species`, `keywords`, `journal`, `doi`, `apa_citation`, `pdf`, `icon`, `summary`). `##` headings in the body populate the sticky on-page TOC.
- Career roles: `_data/roles.yml`, one entry per company with a `section` of `leadership`/`digital`/`research` (chosen deliberately, not inferred), each with a `positions` list; `primary: true` highlights a position.
- License is CC BY 4.0 with an exception for published-journal research PDFs — see `LICENSE` before reusing content.

## Editorial workflow

Decap uses `publish_mode: editorial_workflow` (Draft → In Review → Ready via real GitHub PRs). When making content changes by hand in this repo instead of through the CMS, the equivalent is: work on a branch, open a PR, merge only when ready to publish (merge to `main` = live).
