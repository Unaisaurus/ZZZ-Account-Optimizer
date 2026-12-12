# ZAO alpha setup and verification

## Run the application
- Download the repository ZIP from GitHub and extract it, or enable GitHub Pages for main / root in Settings > Pages.
- Open index.html in a modern desktop browser (Chromium recommended for artwork folder selection).
- Browser storage is tied to the site/origin. Export a JSON backup before switching from local file to hosted site; import on the new origin.
- Start with Quick roster and save ownership. Enter two or three builds in Agents, assign owned W-Engine copies, record inventory, then test a curated team.
- Artwork: extract the Drive collection, select the entire folder in Artwork, then optionally Remember loaded artwork. Restore saved artwork manually after reload. The account JSON does not contain images.
- Never commit account backups, Drive images or fonts. Public app is unofficial and has no backend.

## Browser verification checklist (not yet executed)
1. Open a clean profile, mark ownership in Quick roster, filter, save, reload.
2. Enter partial Agent build, filter and switch pages; return and verify draft fields. Save, reload, verify persisted fields.
3. Assign an engine, record disc set and rank, verify duplicate allocation and level validation.
4. Export, import and confirm account backup; reject malformed backup without replacing current data.
5. Select artwork folder, inspect enemy layers, remember, reload, restore, delete stored pack.
6. Generate endgame plan, save, edit, record actual history result and verify snapshot independence.
7. Test 390px mobile layout, keyboard focus, touch and desktop layout.
8. Check browser console for errors, network panel for unexpected requests, storage quota behavior and missing-image fallback.
9. Do not treat the current team ranking as measured DPS. Validate against in-game version and actual results.

## Hosted deployment
Repository Settings > Pages > Build and deployment > Source: Deploy from a branch > main / (root) > Save. GitHub serves the root index.html. Pages configuration requires repository administrator access; the connected tool cannot set it. No public game artwork or private account data included. Use a backup when changing origins.
