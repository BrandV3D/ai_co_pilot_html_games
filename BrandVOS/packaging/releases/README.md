# Release snapshots

`index.html` in the project root is the current version. Earlier versions keep their own page here so their installers can be rebuilt with the same branding:

- `2026-1.0.0/index.html`: Brand V OS 2026 1.0.0 (before BV Code)

To rebuild an earlier version, run `BRANDVOS_PAGE=../releases/<version>/index.html npm run prepare-app` (so the images that page needs are included), copy its `index.html` over `packaging/desktop/app/index.html`, set `version` in `packaging/desktop/package.json`, then run `npx electron-builder` with the platform flags.
