# CLAUDE.md

## What this repo is
Static marketing site for Tiny Station at tinystation.app, served by GitHub Pages. Plain static HTML and CSS. GitHub Pages builds it with Jekyll; `_config.yml` (copied from tinyterminal-site) keeps CLAUDE.md and .claude off the live site, and no file has front matter, so every page is copied as-is.
Built from the tinyterminal-site template. Game content source: kikanshathomas/ubersoft-company `games/tiny-station/` (store/play-listing.md, store/privacy-policy.md, store/app-ads.txt, brand/).

## Ubersoft working rules (Thomas, CEO, 2026-10-29)
- Every task is its own small branch and its own PR. No umbrella PRs; smaller tasks over large ones.
- Every task belongs to a department: Engineering (code), DevOps (security review, deploys, servers), QA & Security (review, clearance, verification), Design (visual/UX), Product (specs), Marketing, Sales, Support, HR & Finance. The CEO assigns, reviews and reports; the CEO does not do the hands-on work.
- Flow: department builds -> DevOps security review -> QA review -> CEO merges. Nothing merges without QA.
- Never push directly to the default branch, even though GitHub does not block it. Open a PR.
- Nothing reaches production/live (punchi.tv, app store releases, live sites) without QA clearance in the ledger (kikanshathomas/ubersoft-company, company/audit/cleared.md) and Thomas's go.
- Never commit secrets, keys or env files.
- QA & Security owns every product's changelog (changelog.md / changelog.txt, including store release notes) and punchi.tv's What's New (punchi-site src/lib/whats-new.ts). Other departments do not edit them; QA updates them as its own PR when work ships.

## Content (v1, filled 2026-11-17)
Every v1 placeholder is filled from ubersoft-company commit 28c08c8c (`games/tiny-station/`), as copied into this repo's `content/company-sync` branch (PR #2). PR #2 commits `content/` to this repo as the source copy. It is never published: `_config.yml` excludes `content`, so Jekyll leaves it off the live site, and the site branches copy only the files the site needs out of it.
- privacy.html: privacy-policy.md word for word. The effective date stays "[the date tinystation.app goes live]" until go-live; that one-line PR is tracked by the CEO.
- app-ads.txt: byte-identical to store/app-ads.txt.
- Art: favicons, apple-touch-icon, app-icon-*, og.png (1200x630, feature.png scaled to full width on its own cream ground), feature.png/webp and shot-*.png/webp (540x960 crops of icon-512.png and feature.png) are made from brand/. Real v1 screenshots replace shot-* later with no layout change.
- index.html copy: play-listing.md section 1 (short and full description, v1 facts). Never add prices; never claim "no pop-up ads".
- `--green` (#4f7a62) is the "Tiny" wordmark colour in brand/feature.png. BRAND.md and the spec weren't in the content package; re-check against them when they are.
