# Data layer design

Decision: personal data stays local on the user's device. The repo is public and holds logic only: no tattoo docs, placements, versions or photos, in files or in history.

## What the app touches today (index.html)
- `db.collection('tattoos'|'layouts').onSnapshot(...)` to load and live-update
- `db.doc('tattoos/<id>').set(data)` / `.delete()`; `db.doc('layouts/<id>').set(...)`
- `assets.upload(blob)` returns `{id}`; image URL is `'/_blob/'+id` (`imgUrl`)
- localStorage holds UI prefs only (layout, tab, bodyType, hollow); unchanged

## Store interface
```
store.subscribe(coll, cb)        // cb(docs[]) on load and on change
store.put(coll, id, data)
store.remove(coll, id)
store.putAsset(blob) -> id
store.assetUrl(id) -> Promise<url>   // blob: URL
```
The app calls only this interface; the `db` and `assets` calls are replaced one-for-one.

## Backends
1. **ClaudeStore**: wraps the current db and assets. The claude.ai artifact keeps working unchanged.
2. **LocalStore** (used on the public site): data in IndexedDB in the browser, with Import/Export of one JSON file plus an images folder. Where the browser supports the File System Access API, the user can also pick a folder to read and write directly.

Dropped: a GitHub-backed private store. Nothing personal goes to any repo.

## Publishing
- Public repo, GitHub Pages (free), optional custom domain.
- First load on a new device is empty; the user imports their export.
- Before the repo goes public, check that no personal data exists in any file or in git history.

## Risks
- Browser storage can be cleared: show an Export reminder and offer folder sync
- Data is per device: moving devices means export then import
- Photos are large: resize on upload

## Steps
1. Store interface + ClaudeStore (no behaviour change)
2. LocalStore + Import/Export
3. Export the current db and images to a local folder (baseline; not committed)
4. Pages deploy workflow and public-repo audit
