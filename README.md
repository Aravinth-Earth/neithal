# Neithal / Low Tide

A quiet place for loud days: a slow shore, ripples under the pointer and a
shelf of twelve works behind a dialog. Own theme, own origin.

**Live:** https://neithal.332321.xyz · Source: this repository

## What it is

Plain HTML, CSS and JavaScript. No build step, no framework, no runtime
dependencies. The repository is the deployable artifact.

- `index.html` — the shore and the shelf
- `privacy.html` — what it stores
- `neithal.css`, `neithal.js` — the scene, the sound, the shelf
- `assets/` — shared tokens, base, themes, accessibility, shell, icons

## Run locally

```bash
python3 -m http.server 8194
# http://127.0.0.1:8194/
```

## Deploy

Cloudflare Workers static assets. `wrangler.jsonc` sets the asset directory and
the custom domain, so a merge to `main` deploys through Workers Builds;
`npx wrangler deploy` does the same by hand.
