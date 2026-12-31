# PHT — Project Briefing

## Current work
The root `index.html` is being converted from the MVP voting interface into the public landing page for Polish Highlander Tournament. This is a working draft on `fireinx-usprawnienia-mvp`; it has not been merged into `main` or deployed.

## Site content
- PHT3 hero, poster, recruitment status, and Discord calls to action.
- Short introduction to Highlander and onboarding for newer competitive players.
- Current PHT3 map pool, trailer placeholder, patron roster, and past edition statistics links.
- PHT Pick’Em overview and expandable rules for test phase, live questions, match picks, streaks, and prizes.
- Draft account verification explanation. The verification flow is not implemented.

Recruitment date and link are configured in `PHT_CONFIG` in `index.html`. Patron names, links, and avatar paths are configured in the same object. Current patron links and avatars are placeholders until their assets and URLs are supplied.

## Assets
- `assets/yard-background.png` remains the page background.
- `assets/pht-logo.png` is the supplied PHT logo.
- `assets/pht3-poster.jpg` is the supplied season 3 poster, optimized for web display.

## Existing MVP project
The current production application is preserved unchanged on `main` at commit `3b38b01860cde9ba842e6060b22a86c5674227aa`. It can also be found in the local `mvp.tf-archive` branch created from that commit. Keep the existing API Functions, database integration, `vendor/`, and `legacy/` files intact while the PHT page is being developed.

## Deployment
Do not deploy or change domain settings as part of this draft. `main` and the production domain remain unchanged. Domain and archive routing need a separate decision before launch.

