# PHT — Project Briefing

## Current site

The root `index.html` is the public landing page and information hub for Polish Highlander Tournament 3. The `main` branch is deployed through Vercel; the complete previous MVP application is preserved separately on `mvp.tf-archive`.

## Content

- PHT3 tournament overview, promotional poster, Discord calls to action, recruitment status, and prize highlights.
- Introduction to Highlander, onboarding for newer players, and the PHT3 mentor roster.
- Patron roster with YouTube channel links, avatars, and selected TF2 video thumbnails.
- PHT Pick’Em overview and expandable rules.
- Trailer placeholder, account verification overview, and PHT3 map list.
- Short section URLs, including `/patroni` and `/mentorzy`, are routed by the page script; Vercel rewrites them to `index.html`.

Recruitment status and date, plus patron channel, avatar, and video links, are configured in `PHT_CONFIG` in `index.html`.

## Assets

- `assets/yard-background.png` remains the page background.
- `assets/pht-logo.png` is the supplied PHT logo. `assets/pht3-poster.jpg` is the lightweight page preview; the full-resolution poster opens from `assets/pht3-poster-full.png`.
- `assets/medals/` contains the provided medal previews converted to WebP. Thumbnails open a larger dialog preview.
- `assets/maps/` contains local map preview images. The map cards link to TF2Maps pages or search results.

## MVP archive

The former complete MVP application, including its original root UI, API Functions, database integrations, vendor files, and legacy interface, is preserved on `mvp.tf-archive` at commit `3b38b01860cde9ba842e6060b22a86c5674227aa`.

## Deployment

The PHT site is deployed from `main` through the Vercel Git integration. Keep the MVP archive branch intact.
