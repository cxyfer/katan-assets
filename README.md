# katan-assets

Static visual review assets (WebP) for [`cxyfer/katan`](https://github.com/cxyfer/katan).

This repository stores review screenshots and pull request visual evidence separately from the main code repository to keep `cxyfer/katan` lightweight.

## Layout

- `screenshots/` — Reference UI review captures moved from `cxyfer/katan`'s `docs/screenshots/` (index and per-set documentation remain in [`cxyfer/katan/docs/screenshots/README.md`](https://github.com/cxyfer/katan/blob/master/docs/screenshots/README.md)).
  - `current/`, `hand-cards/`, and `discard-prompt/` were recaptured from `cxyfer/katan@c60f415` (v0.4.8) on 2026-12-06.
  - All other sets were migrated from `cxyfer/katan@c60f415` and converted from PNG to WebP (`quality=85, method=6`).
- `pr-assets/` — Pull request review images migrated from `cxyfer/katan`'s `pr-assets` branch and converted from PNG to WebP (`quality=85, method=6`).

## Format & Tooling

All images are stored as `.webp`. To convert new PNG captures and check for duplicates before committing, use the scripts in `cxyfer/katan`:

```sh
python3 scripts/screenshots/convert-to-webp.py <source-png-dir> <target-webp-dir>
python3 scripts/screenshots/check-duplicates.py <path-to-katan-assets>/screenshots
```
