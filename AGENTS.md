# offlinecompendium

Static site build of the Offline Knowledge Compendium: an offline-first PWA of HTML survival and rebuilding guides, interactive tools and JSON data. It has no README, package manifest, build scripts or CI; the last commits are from 2026-02, so treat it as a published snapshot in maintenance.

## Layout
- `index.html`, `sw.js`, `manifest.json` — app shell, service worker, PWA manifest
- `js/` — app modules loaded by `index.html`; `categories-generated.js` and `categories-data.js` are generated (see Rules)
- `data/` — guide, category, skill, glossary, learning-path and search-index JSON
- `tools/` — interactive tool pages; `tools/d3.min.js` and `tools/html2canvas.min.js` are vendored libraries
- `public/index.html`, `robots.txt`, `sitemap.xml` — hosting files

## Rules
- `js/categories-generated.js` and `js/categories-data.js` are marked generated from `data/categories.json`, but the generator they name is not in this repo. Don't hand-edit them; ask the owner where the source lives.
- `sw.js` caches by `CACHE_VERSION` and drops caches without the current version. Bump it when you change cached files so installed copies drop their old caches.
- Don't edit the vendored `*.min.js` files under `tools/`.
- Work on a branch; never commit to `main` directly.

## Memory
- No plans, decisions or handoff files exist in this repo yet.
- At handoff, record branch, commit, checks run and the first next action in the PR description.
