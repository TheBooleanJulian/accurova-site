<p align="center"><img src=".github/assets/hero.png" alt="Accurova Site: Static site source for accurova.com — a commercial photography studio site" width="100%"></p>

<div align="center">

# Accurova Site

**Static site source for accurova.com — Julian Cheung's Singapore photography practice.**

![HTML](https://img.shields.io/badge/-HTML-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/-CSS-1572B6?logo=css3&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
[![Accurova](https://img.shields.io/badge/part%20of-Accurova-00E5FF)](https://accurova.com)
<!-- tbj:badges:end -->

</div>

---

## What it does

Pure HTML/CSS site for Accurova, a Singapore photography practice, with no build pipeline or JS framework — deployed as static files on Zeabur. It currently runs at the staging domain `home.accurova.com` until it's ready to replace the live Pixieset marketing site; `robots.txt` blocks crawling until that cutover. See [markdown/PLAN.md](markdown/PLAN.md) for the full build plan, page specs, and content-integrity rules — most importantly, never inventing business facts (pricing, testimonials, review counts, etc.) — and [markdown/STATUS.md](markdown/STATUS.md) for what's actually done vs. still outstanding right now.

## Features

- Shared header/nav/footer injected into every hand-authored page via `partials/header.html` / `partials/footer.html` and `scripts/build_includes.py`, using `<!--INCLUDE:HEADER-->`/`<!--INCLUDE:FOOTER-->` markers
- Case studies generated from JSON source-of-truth files (`case-studies/data/*.json`) via `scripts/generate_case_studies.py`, so each story's page is never hand-edited directly
- `data/business.json` as the canonical source for business info, with unverified fields explicitly marked so nothing gets published as fact prematurely
- Design system (`assets/style.css`) built on a void/teal/gold palette with Space Grotesk for display type and JetBrains Mono for labels/data
- Header is 4 grouped items (Work / Services / Pricing / About, CSS-only dropdowns) plus a single Book Consult CTA; the hamburger menu is a few lines of inline JS in the partial
- Case studies are the portfolio: `/case-studies/` has a two-level filter (top-level category chips → sub-chips) driven by each story's `cat` / `tags` fields and the `TAXONOMY` list in `scripts/generate_case_studies.py`. Deep-link a category with `case-studies/index.html#video`. `/portfolio/` and `/portfolio/product.html` are redirect stubs kept only so old links keep working
- Dedicated service, portfolio, and case-study sections, each following a consistent template/component pattern (`.work-grid`, `.meta-row`, `.filter-chip`, `.cta-band`, etc.)
- `robots.txt` blocking crawling on the staging domain until the real cutover
- Custom `Caddyfile` at the repo root, overriding Zeabur's auto-generated one so `errors/not-found.html` is wired up correctly as the 404 handler (see Deploy below)

### Tagging a case study

Each `case-studies/data/*.json` has `cat` (top-level category) and `tags` (sub-filters). `cat` is one or more of `commercial`, `corporate`, `events`, `people`, `sports`, `aerial`, `creative`, `video` (space-separated); `tags` is a list of sub-filter slugs. A wedding video would be `"cat": "events video", "tags": ["weddings", "event-videography"]`. If `cat` is omitted it falls back from `category` (see `CAT_DEFAULT` in the generator). Categories with no story yet show a "being added" message instead of an empty grid. To add or rename a category or sub-filter, edit `TAXONOMY` in `scripts/generate_case_studies.py` and re-run it.

## Tech Stack

| Layer | Choice |
|---|---|
| Markup/Styling | Plain HTML + `assets/style.css` — no framework, no npm |
| Build tooling | Python scripts (`scripts/build_includes.py`, `scripts/generate_case_studies.py`) — no JS build step |
| Hosting | Zeabur (static files via Caddy), auto-deployed on push to `main` |

## Screenshots

![Home page headline with quote and WhatsApp buttons](docs/screenshots/home.png)

![Pricing page with three package tiers](docs/screenshots/pricing.png)

## Setup / Quick Start

No install needed — this is a static site with two small Python helper scripts.

```bash
git clone https://github.com/TheBooleanJulian/accurova-site
cd accurova-site

# rebuild shared header/footer into every hand-authored page
python scripts/build_includes.py

# regenerate case-study pages from case-studies/data/*.json
python3 scripts/generate_case_studies.py
```

Then open `index.html` directly, or serve the folder with any static file server.

## Project Structure

```
index.html                  homepage
robots.txt                  blocks crawling on the staging domain
Caddyfile                   custom Zeabur/Caddy config — see Deploy below
errors/not-found.html       404 page, served via Caddyfile's handle_errors (root-absolute links —
                             it must render correctly no matter what missing URL triggered it)
services/                   service pages (template: services/product-photography.html)
portfolio/                  redirect stubs to case-studies/ (old URLs only)
case-studies/
  template.html             page shell used to generate each story
  index-template.html       landing page shell (filter chips)
  data/*.json               one JSON file per case study (source of truth)
  <slug>/index.html          <- generated, don't hand-edit
  index.html                 <- generated, don't hand-edit
scripts/build_includes.py         renders partials/*.html into every page's INCLUDE markers
scripts/generate_case_studies.py  regenerates case-studies/*/index.html from data/*.json
partials/header.html        canonical nav, injected into every page
partials/footer.html        canonical footer, injected into every page
data/business.json          canonical business info — TODO fields are unverified, don't publish as fact
assets/style.css            shared design system
markdown/                   PLAN.md (scope/specs/rules), STATUS.md (done vs. outstanding),
                             CASE-STUDIES-GUIDE.md, HOMEPAGE-CASESTUDY-ARCHITECTURE.md (not-yet-executed brief)
```

The full site plan — page specs, positioning, SEO/GEO/technical requirements, migration/launch checklist — is in [markdown/PLAN.md](markdown/PLAN.md). For current progress against it, see [markdown/STATUS.md](markdown/STATUS.md).

## Working with case studies

Details in [markdown/CASE-STUDIES-GUIDE.md](markdown/CASE-STUDIES-GUIDE.md); short version:

```bash
cp case-studies/data/_TEMPLATE.json case-studies/data/<slug>.json
# fill in the JSON, point images at assets/case-studies/<slug>/
python3 scripts/generate_case_studies.py
git add -A && git commit -m "case study: <slug>" && git push
```

## Deploy

Static files served on Zeabur via Caddy — push to `main` and it deploys automatically.

Zeabur's static buildpack normally auto-generates its own Caddyfile, and it does something surprising: if it finds a root-level file literally named `404.html`, it switches the whole site into an MPA-fallback mode that ended up 404-ing every request, including `/`. The repo now ships its own [`Caddyfile`](Caddyfile) at the root, which Zeabur uses in place of its auto-generated one — it serves static files normally and explicitly rewrites 404s to `errors/not-found.html` (not `404.html`, to avoid re-triggering that auto-detection). If you ever touch `Caddyfile`, redeploy and confirm `home.accurova.com/` and a deliberately bad URL like `home.accurova.com/does-not-exist` both resolve as expected.

## Status / Roadmap

See [markdown/STATUS.md](markdown/STATUS.md) — kept current there rather than duplicated here.

## Changelog

- **2026-11-18** — Placeholder scaffolds for the portfolio: 25 new `[PLACEHOLDER]` case studies so every case-study filter chip has a story to replace (32 total), and every `picsum.photos` image swapped for a labelled local placeholder file (`assets/case-studies/<slug>/`, `assets/home/`, `assets/services/`). Overwrite the file with the same name to go live with a real image. Workflow + full list in [markdown/CASE-STUDIES-GUIDE.md](markdown/CASE-STUDIES-GUIDE.md).
- **2026-11-17** — Homepage re-laid-out after custore.co's section flow (centred hero → coverflow reel → stats → proof → bento → before/after → case studies → winding 4-step path → comparison table → testimonial slider → quote form → logo CTA), keeping Accurova's own palette and type and only existing, real content. The quote form has no backend: it opens a pre-filled WhatsApp message or email. Placeholder "Insights" section dropped (and its Resources/Guides links); footer regrouped into Explore / Company / Reach us across all pages. Homepage styles are the `h-` block at the end of `assets/style.css`
- **2026-09-29** — Case studies now supersede the portfolio: the two-level category filter moved to `/case-studies/`, `/portfolio/*` became redirect stubs, and the nav, footer, homepage, 404, sitemap and case-study templates point at Case Studies
- **2026-09-28** — Simplified the header (9 links + 2 CTAs → 4 grouped items + 1 CTA, working mobile menu); portfolio filter reorganised into 9 top-level categories with sub-filters incl. Video; portfolio meta/title and footer updated to match
- **2026-09-28** — Consolidated planning docs into `markdown/PLAN.md` + `markdown/STATUS.md`; promoted About/Pricing/Contact/Testimonials to dedicated pages; fixed the Zeabur/Caddy 404 routing bug; corrected the SME500 Award 2026 accreditation (real, verified) and added the real UEN
- **2026-08-25** — Replaced fabricated placeholder content with real content pulled from the live accurova.com site
- **2026-08-25** — Phase 1 foundation: shared nav/footer, business data source, 404 page, staging `robots.txt`
- **2026-08-25** — Initial commit of the Accurova site

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>An <a href="https://accurova.com">Accurova</a> tool · Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
