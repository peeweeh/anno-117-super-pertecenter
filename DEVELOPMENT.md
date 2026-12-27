# Development Guide - Pentecenter Trade Booster

> Maintainer-facing guide. User-facing info lives in README; full history in CHANGELOG.md.

## Release Checklist (when shipping a new version)
1) Bump `Version` in modinfo.json; update README badge + Latest Release summary.
2) Sync docs to `data/base/config/export/assets.xml` (Pentecenter GUID 37222 and Epholkion/Nile Skiff GUID 154038 share cargo 9, speed 30.0, accel/dec 3/3, rotation 50, slots 2, and build time 10s; health is vanilla).
3) Update CHANGELOG.md with the new entry; keep README to a short highlight + link.
4) Refresh mod.io block in README (summary, stats, changelog pointer, File to Upload `super-pertecenter-v<version>.zip`); the description HTML lives in `modio.html`.
5) Package:
```
cd /path/to/anno-117-super-pertecenter && zip -r super-pertecenter-v$(jq -r '.Version' modinfo.json).zip \
  modinfo.json data/ README.md LICENSE \
  -x "*.git*" "*.github*" "*.vscode*" "*plans/*" "*references/*" "*scripts/*" "*guids*" "*.zip"
```
6) git status -> commit "Release <version>" -> tag `v<version>` -> push and push tags (force tag only if replacing an existing release).

## Notes
- Prefer merge ModOps; keep XML readable.
- Keep README user-friendly; reserve detailed instructions here.
- Update mod.io description text at each release to match README stats and version.
