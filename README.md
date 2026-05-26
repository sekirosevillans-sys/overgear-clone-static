# Overgear Static Clone

Static, deploy-ready clone of the Overgear storefront experience, prepared for QA, visual review, and temporary hosting.

Live preview:

https://mediumblue-newt-753467.hostingersite.com/index.html

## Overview

This repository contains a pre-rendered static capture of an MMO boosting marketplace UI. The original React/Next.js runtime was removed from the served pages and replaced with a small vanilla JavaScript repair layer so the static copy can be browsed without hydration, build steps, or backend services.

The current production repair layer is:

`overgear-static-repair-v3`

## What Works

- Static navigation between captured pages.
- Local routing for internal Overgear links.
- Main games carousel next/previous controls.
- Best Deals section scroll behavior.
- `Explore All Deals` button without jumping to the live Overgear domain.
- Header catalog/menu toggle.
- Cookie and blocking overlays suppressed for static browsing.
- Search form fallback for static demo mode.

## Project Structure

```text
.
|-- index.html                 # Restored and repaired homepage
|-- games/                     # Captured game and product pages
|-- guides/                    # Captured guide pages
|-- legal/                     # Captured legal pages
|-- orders/                    # Static account/order placeholder pages
|-- profile/                   # Static profile placeholder pages
|-- CODEX_HANDOFF.md           # Detailed repair/deployment log
|-- architecture.md            # Project notes
|-- bugs.md                    # Known issues and fixes
|-- gemini.md                  # Gemini/Antigravity project guidance
`-- tasks.md                   # Task tracking notes
```

## Verification Snapshot

Final remote QA was performed against:

`https://mediumblue-newt-753467.hostingersite.com/index.html?qa=1779768063`

Verified results:

- `overgear-static-repair-v3`: present.
- Legacy `ESCUDO INTERCEPTOR`: absent.
- `Explore All Deals`: keeps the user on the temporary domain and scrolls to `#sections-products`.
- Active Matter card/link: points to `/games/active-matter/index.html`.
- Games carousel:
  - Initial: `translate3d(0px, 0px, 0px)`
  - Next: `translate3d(-1120px, 0px, 0px)`
  - Previous: `translate3d(0px, 0px, 0px)`
- Homepage title restored:
  - `MMO Boosting Services - Buy and Sell In-Game Items in Online Games | Overgear.com`

## Local Preview

From the repository root:

```powershell
python -m http.server 8777
```

Then open:

```text
http://127.0.0.1:8777/index.html
```

## Deployment

The project is deployed as static files. No build command is required.

The final deployed archive was created from the repository root and uploaded through Hostinger MCP using `hosting_deployStaticWebsite`.

Latest deployed archive:

```text
C:\Users\gegeusus\.gemini\antigravity-ide\scratch\overgear_clone_final_fixed_20260525_224820.zip
```

## Important Notes

- This is a static QA/demo capture, not the official Overgear application.
- Backend flows such as login, checkout, payments, live account state, and cart persistence are intentionally disabled or mocked.
- Do not reintroduce the old `ESCUDO INTERCEPTOR` script. It breaks carousel behavior and can route users away from the static domain.
- If Antigravity/Gemini edits `index.html`, verify that the homepage title and `#sections-products` remain intact.

## Maintenance Checklist

Before deploying a new archive:

1. Confirm `overgear-static-repair-v3` exists in `index.html`.
2. Confirm `ESCUDO INTERCEPTOR` is absent.
3. Confirm `Explore All Deals` does not change `location.href`.
4. Confirm links to game pages are local paths, not `https://overgear.com/...`.
5. Confirm the main carousel next/previous buttons change the track transform.
6. Update `CODEX_HANDOFF.md` with what changed and how it was verified.
