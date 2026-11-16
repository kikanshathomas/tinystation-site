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

## Placeholders still open (v1)
ubersoft-company was not readable when v1 was built, so these are marked PLACEHOLDER (HTML comments, and `.ph` / `.ph-tag` on the page) and must be filled from it:
- privacy.html: the exact text of `games/tiny-station/store/privacy-policy.md`, word for word.
- app-ads.txt: the exact contents of `games/tiny-station/store/app-ads.txt`.
- All art (favicons, apple-touch-icon, app-icon-*, og.png, feature.png/webp, shot-*.png/webp): regenerate from `brand/icon-512.png` and `brand/feature.png`. Shots stay 540x960; og.png stays 1200x630 with the art filling the canvas.
- index.html: the lede, the "What's inside" intro, the feature paragraphs, the stats band numbers, three benefit cards, two FAQ answers and the footer's first legal line, all from play-listing.md v1 facts. Add filled FAQ answers to the FAQPage JSON-LD.
- `:root` colours: the shared tokens are copied from tinyterminal-site; re-check them against `games/idle-airport/style/tokens.js` and `brand/BRAND.md`.
