# tinystation-site

Public marketing site for Tiny Station (Tiny series #2). The game's full title is Tiny Station: Idle Trains. The intended address is [tinystation.app](https://tinystation.app). Ubersoft.

## What this repo is

This repo is the website. The game source, tests, and build are in [tinystation-dev](https://github.com/kikanshathomas/tinystation-dev). The Android package for Google Play is [tinystation](https://github.com/kikanshathomas/tinystation).

## Current state

`main` holds this README and nothing else. GitHub Pages is turned off on this repository.

[tinystation.app](https://tinystation.app) is registered. The hostname currently shows a Namecheap parking page.

The first website draft is in two open pull requests:

- [#1](https://github.com/kikanshathomas/tinystation-site/pull/1) (`marketing/tiny-station-site-v1`) — static HTML in the same shape as [tinyterminal-site](https://github.com/kikanshathomas/tinyterminal-site), with a `CNAME` of `tinystation.app`.
- [#2](https://github.com/kikanshathomas/tinystation-site/pull/2) (`content/company-sync`) — store text, privacy policy, `app-ads.txt`, and brand art under `content/`, copied from `ubersoft-company` `games/tiny-station/`.

## How it would be published

The working example is tinyterminal-site at tinyterminal.app. GitHub Pages serves that repo's `main` branch from the repository root. A `CNAME` file names the custom domain. There is no separate deploy workflow.

The same path applies here, after review:

1. The site files from the draft pull requests land on `main`.
2. GitHub Pages is enabled for the `main` branch, root folder.
3. DNS for `tinystation.app` is pointed at GitHub Pages. The draft `CNAME` is `tinystation.app`.
4. Jekyll is the Pages copy step only (`theme: null` in the draft `_config.yml`). That file already excludes `CLAUDE.md`, `.claude`, and `content`. Before go-live, the exclude list should also name `README.md` and `docs/`, so repository documentation stays off the public site.

Go-live still waits on QA clearance in the company ledger and on Thomas's go. The draft leaves the privacy-policy effective date as a placeholder for a separate one-line change at launch. Until Pages and DNS are switched, the domain stays on the parking page.

`main` has no `docs/` folder and no hand-written source files. The library pages (overview, architecture, setup, deploy) belong here once the site itself is on `main`. Until then this README is the whole document.
