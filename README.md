# FocusCaseX Main-Web — the official website

The **public website of FocusCaseX**, live at
**<https://stromplayz.github.io/FocusCaseX-Main-Web/>** — marketplace, docs,
install/downloads and the API endpoints every client reads, all from one repo.

What lives here:

- **Marketplace** — the extension hub: capsules, Extensions, themes, templates,
  snippets and WorkBenches the app installs on demand.
- **Docs** — the deep dives: getting started, bundles, WorkBenches, MCP, CLI,
  security, extensions (`docs/`).
- **Install & downloads** — the install guide and the binaries it links
  (`download/*.apk`, `download/*-Desktop-*.exe`).
- **API endpoints** — `api/core.json` + `api/registry.json`, the API mediator
  contract below. The app never depends on its own repos for updates: it pulls
  from this site.

## How it's built & published

A **static multi-page site** — hand-authored HTML, vanilla JS, no framework, no
bundler. GitHub Pages serves branch `main` directly; `.nojekyll` keeps Pages
from processing anything. Publishing is `git commit && git push` — Pages
redeploys automatically. Three Node scripts keep the generated parts honest:

| Script | Job |
| --- | --- |
| `node scripts/build-registry.mjs` | validates every referenced asset on disk, rebuilds `api/registry.json` from `catalog.json` + `releases.json` |
| `node scripts/build-site.mjs` | regenerates `assets/icons.js` from `site/icons.json`; validates catalog counts |
| `node scripts/build-workbench-pages.mjs` | regenerates the WorkBench pages from `catalog.json` + `workbench.json` |

CI (`.github/workflows/ci.yml`) rebuilds the registry on every push and fails
the build if the committed `api/registry.json` is stale.

## The repo map

| Repo | What it holds |
| --- | --- |
| [`FocusCaseX-Main-Web`](https://github.com/stromplayz/FocusCaseX-Main-Web) — this repo, public | The official website: marketplace, docs, install/downloads, `api/*.json` endpoints |
| [`FocusCaseX-Vercel-Demo`](https://github.com/stromplayz/FocusCaseX-Vercel-Demo) — private | The web demo source, deployed at [focuscasex.vercel.app](https://focuscasex.vercel.app) |
| [`FocusCaseX-Android`](https://github.com/stromplayz/FocusCaseX-Android) — private | The Android app source (APK builds) |
| [`FocusCaseX-Desktop`](https://github.com/stromplayz/FocusCaseX-Desktop) — private | The Windows desktop app source (EXE builds) |
| [`FocusCaseX-CLI`](https://github.com/stromplayz/FocusCaseX-CLI) — public | The `fcx` npm CLI |
| [`FocusCaseX-Account-Manager`](https://github.com/stromplayz/FocusCaseX-Account-Manager) — private | The accounts & licences system: registry snapshot, grants/drops, admin console |

---

## The API mediator contract

Two static JSON endpoints (no server, no build — plain files on Pages):

### `api/core.json` — the mandatory core (fetched on every app boot)

```jsonc
{
  "schema": "fcx.market.core.v1",
  "version": "2.2.4",              // the core version stamp
  "flags": { ... },                // remote feature flags
  "announcement": {                 // rendered by the core-announcement surface
    "id": "core-v2-2-4-2026-11",
    "title": "Official news: the hosted Clinic sidebar now ships in the core",
    "level": "update",
    "action": { "label": "DOWNLOAD UPDATE V2.2.4", "kind": "core-pull" }
  },
  "corePlugins": [                  // pulled by the core-updater on user confirmation — 8 extensions in v2.2.4
    { "id": "core-ui", "version": "2.0.0",
      "files": { "manifest": "plugins/core-ui/manifest.json", "main": "plugins/core-ui/main.js" },
      "enable": true }
    // … the other 7 (focuscasex-sbl, update-v2-notifier, quick-actions-v2,
    //    core-settings, core-pages, core-cmds, core-modes) follow the same shape
  ],
  "coreCss": ["core/core.css"]      // site-relative CSS files applied as the core layer
}
```

### `api/registry.json` — the catalog (rebuilt by `scripts/build-registry.mjs`)

Every published item with metadata + a `files` map. The app merges it into its in-app Marketplace:
remote-only items become first-class installable cards; version bumps drive update badges.

### Assets — pulled on demand

`plugins/<id>/main.js`, `capsules/<id>/spec.mdui`, `themes/<id>.json`, `templates/<id>.md`, `snippets/*.css` —
raw files fetched only when an install/update needs them.

---

## The core update flow

```
app boot ──▶ fetch api/core.json (stale-while-revalidate)
             │
             ├─ flags + featured picks applied
             ├─ announcement ──▶ core-announcement banner (pixel-art)
             │                        │
             │                        ▼ user confirms
             │                   core-updater: check ▶ pull corePlugins + coreCss
             │                        ▶ install (disk, or in-memory on read-only hosts)
             │                        ▶ enable ──▶ core-ui customization is live
             └─ no redeploys: publish here, clients pull on their next boot
```

**Core extensions are ordinary extensions once installed** — they run through the same plugin host + CSS system as any
extension. That's the point of Update v2: *core-ui modification rides the plugin system*, so the app's default
chrome (settings, sidebar, left/right panels, tabs) can evolve entirely from this repo.

## Publishing a new item

1. Add the asset folder(s): `plugins/<id>/`, `capsules/<id>/`, `themes/<id>.json`, `templates/<id>.md`, `snippets/*.css`.
2. Add its entry to **`catalog.json`** (metadata + `files` map, site-relative paths).
3. Rebuild the registry and commit:

   ```bash
   node scripts/build-registry.mjs
   git add -A && git commit -m "publish: <id>" && git push
   ```

   Pages redeploys automatically; every client sees it on its next boot.

## Syncing from the app repos

The app source repos carry `scripts/publish-marketplace.mjs` (run via `npm run sync:marketplace`): it copies the
app's bundled plugins, capsules and snippets into this repo, refreshes `catalog.json` metadata, rebuilds the
registry and pushes — keeping site and app in lockstep.

## Site layout

```
api/                     JSON endpoints: core.json (boot payload) + registry.json (generated catalog — never hand-edit)
catalog.json             hand-edited source of truth for marketplace metadata
releases.json            app release database (folded into api/registry.json)
plugins/ capsules/ themes/ templates/ snippets/    the assets, fetched on demand
core/                    the mandatory core layer (core.json, core.css, core plugins)
download/                in-repo binaries (Android APK / Windows desktop EXE)
install/                 install & downloads page
marketplace/             browse + item-detail pages
docs/                    docs pages
workbenches/             WorkBench showcase pages + workbench.json
updates/                 release-notes blog (data in assets/updates-data.js)
registry/                licence vault data (snapshot.json, grants/, drops/)
scripts/                 build-registry.mjs · build-site.mjs · build-workbench-pages.mjs
assets/                  app.js runtime, styles, icons, motion clips
.nojekyll                serve everything as-is
```

## License

MIT — see [LICENSE](LICENSE).
