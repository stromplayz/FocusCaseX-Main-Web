# FocusCaseX downloads

Binaries served straight from this directory by GitHub Pages — the install
page links here directly, and the release feed points clients at these files.

| File | Kind | Version |
| --- | --- | --- |
| `FocusCaseX-v2.13.0.apk` | Android app | 2.13.0 · versionCode 44 · core 2.2.4 — **current** |
| `FocusCaseX-v2.12.0.apk` | Android app | 2.12.0 · versionCode 43 · core 2.2.4 — previous |
| `FocusCaseX-Desktop-v1.4.1.exe` | Windows desktop | 1.4.1 — **current** |
| `focuscasex-web-offline.zip` | Offline web bundle | pulled by `fcx web pull` |

Older builds are retired from this directory; the version history lives in
[`../releases.json`](../releases.json) (the app release feed), which
`scripts/build-registry.mjs` folds into `api/registry.json`.

**Bumping a version:** add the new binary here, add a release entry to
`releases.json`, repoint the install-page hrefs (`install/index.html`),
update the table above, then run `node scripts/build-registry.mjs` and
commit everything together (CI rejects a stale `api/registry.json`).
