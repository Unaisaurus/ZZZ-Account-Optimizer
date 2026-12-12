# ZZZ Account Optimizer (ZAO) — v0.10 alpha

Open `index.html` directly in a modern browser. No installation, account, network access, server, or credentials required. Alternatively serve the folder with `python -m http.server 8000` and visit `http://localhost:8000`. Browser storage is origin-specific; export a JSON backup before moving between file URLs, servers, or devices.

## What's implemented
- Provisional name catalog derived from the previously inspected asset filenames (65 Agents, 100 W-Engines, 43 Bangboo, 32 disc sets and a starter material inventory).
- Agent ownership, levels and promotion caps, base skill levels, Mindscapes, core skills, six disc slots (rank, level, set, main stat and free-text substats), W-Engine assignment, optional metadata and notes.
- Physical W-Engine copies with individual levels, caps and refinements; one copy can be assigned to only one Agent at a time.
- Bangboo and materials tracking; unknown values are distinct from zero.
- Manual one-to-three squad planning with Agent reuse and optional Bangboo reuse checks; no automatic ranking yet.
- Acquisition preferences: default excludes intentional limited S-rank Agent duplicates, prioritizes new Agents, and treats signature W-Engines as exceptional purchases. Owned Mindscapes remain recordable.
- Local storage, JSON backup/restore, basic validation, and custom catalog entries.

## Data and assets
The catalog is embedded as a versioned JSON block (`#catalog`) separate from the account save. It is an asset-derived name seed, not a verified game database. IDs are category-scoped name slugs; preserve them when renaming entries in future versions (migrate to explicit stable IDs before adding authoritative metadata). No art has been redistributed. Four missing material icons from versions 3.2 and 3.4 are reported; names and mechanics remain to be verified. For sprite sheets prefer extracting a static first frame when layout is verified; transparent boss portraits can be composited over a shared background. Never infer game mechanics from artwork alone.

## Next milestones
1. Verify complete game catalog and authoritative data sources, upgrade cost tables, rank/attribute/specialty/faction, character kit interactions and challenge rules; record provenance and game patch for every dataset.
2. Separate catalog into modular files with explicit stable IDs, version migrations and an asset manifest; add data/asset validation.
3. Implement exact material-cost calculations, equipment compatibility, then team synergy scoring with explanations and confidence levels.
4. Add constrained multi-squad search, enemy matchups and resource/acquisition optimization. Do not output fake DPS or unverified exact scores.
5. Improve structured disc substats and inventory; evaluate supported account imports and artwork usage permissions before public deployment.

## Limitations
This is a dependency-free first slice rather than the proposed React/TypeScript/Vite stack; it is deliberately usable offline and can be migrated later. Local storage is not cloud sync. There is no automatic combat analysis, exact farming calculation, account API import, or verified full current game database yet. Skill levels are recorded before Mindscape bonuses. Do not commit exported account backups. Keep backup files private.

Unofficial fan project; not affiliated with HoYoverse.

## Tests
`node tests/logic.cjs` runs logic and view-template smoke tests with a stub DOM. Full browser interaction testing remains unverified.

## v0.2: Combat skill investment calculator
Select an owned Agent, confirm the chip family, and set each base skill target or leave it excluded. The app totals published standard per-level costs, subtracts recorded inventory without treating unknown quantities as zero, and flags incomplete starting data. This does not account for Agent-level prerequisites, promotion, Core Skill, EXP, material crafting or farm rates. The table has source URLs and a review date in `data/skill-costs.json`. The reviewed source is not proof of every current patch exception; special attribute chip families require confirmation. Run `node scripts/sync-data.cjs` after editing the table and `node tests/logic.cjs` before committing. Personal save schema and key are unchanged.

## v0.3: Agent identities and promotions
Partial reference-backed Agent defaults are keyed by existing catalog IDs; saved user values take precedence. Unreviewed entries remain available for manual entry, not treated as verified. See `data/agents.json` for sources and coverage, including five example Core Skill material mappings (not a Core Skill cost calculator). Promotions calculate incremental standard cap unlocks for all seven specialties and show raw inventory shortfalls. EXP and training costs, substitutions, crafting, full kit data, active banner availability and current-patch exceptions remain unverified. Run `node scripts/sync-data.cjs`, `node tests/logic.cjs`, and `node tests/promotions.cjs` after data edits. Save schema unchanged.

## v0.4: Version 3.4 roster and Agent growth
All 65 seed identities populated, with Kafka marked upcoming (2027-01-01), Robin released and free claim noted, and Pyrois I-Rank / nonstandard costs excluded. No automatic ownership or save migration. Two separately announced future Agents tracked outside the catalog. Review date 2026-12-11; pool does not describe customized channels. Sources may still disagree; all fields editable. Growth page calculates standard Core node costs (confirmed mappings or manual material selections), EXP and equivalent logs. Unknown within-level EXP assumes zero; no training Denny, mixed log optimization, or special growth costs. Four officially named v3.2/v3.4 missing art items recorded. Run `node tests/growth.cjs` plus existing tests after syncing. Full browser testing pending.

## v0.5: Team analyzer research preview
41 reviewed Additional Ability predicates, 29 curated candidates, level readiness sorting, owned roster filtering, an arbitrary three-Agent activation inspector, exhaustive allocation of up to three non-overlapping curated squads, and one-missing-Agent opportunities. This is not a combat ranking, full combination generator, or challenge-specific simulation. No W-Engine or Mindscape acquisition assumed. Sources are per rule and candidate; candidate explanations summarize guide-based interactions, not measured damage. Same-attribute checks exact names only. Additional Core Skill mappings use named material guides. Run `node tests/teams.cjs` and existing tests after syncing. Browser interaction testing remains outstanding.

## v0.6: Equipment compatibility and build review
Partial W-Engine specialties, 31 Bangboo conditions, 26 Drive Disc set records and 10 character guide examples. Build review shows existing copies, assignments, set bonuses, and recorded investment; team cards display build snapshots, duplicate nonstacking 4-piece effects and owned Bangboo conditions. Bangboo selections are not globally allocated and not damage rankings. Special element matching remains unknown, not false. No assumed new W-Engine purchases. Source coverage is incomplete and effect strength/uptime not calculated. Run `node tests/equipment.cjs` and existing tests. Save schema unchanged.

## v0.7: Endgame planner
Versioned December 2–18 Deadly Assault Trial snapshot, separate Adversity preset, announced Phase II/III lineups (unknown conditions), and editable Shiyu Defense Phase I rooms for today's reset. Official Shiyu phase buffs are documented but not mapped to unverified rooms. Add nine current-patch candidates and three official W-Engine identities. Solve non-overlapping curated Agent teams with optional locked squads, then assign owned Bangboo globally (active conditions, filled slots, level). Lexicographic objective is an explicit heuristic, not measured damage. User-editable room conditions; save to an existing-format squad plan with optional challenge metadata. Snapshot expiry warns rather than silently updating. No equipment sharing, real score simulation, or joint Agent/Bangboo optimization. Test: `node tests/endgame.cjs` and existing suites; `node scripts/sync-data.cjs` after data edits. Full browser interaction testing still pending.

## v0.8: Shared investment portfolio and performance history
Persist optional per-Agent upgrade targets, shared inventory shortfalls, an EXP-equivalent pool and editable farming assumptions. Battery costs are sourced; yields are user-entered. The separate-material scenario excludes co-drops, synthesis, training Denny, passive income and RNG; unknown costs and inventories are identified. Three free weekly claims shared globally. History stores manually recorded results with build/equipment snapshots; does not infer causation or automatically rank combat performance. Old schema-1 backups are accepted; optional fields validated on load/import. Run `node tests/portfolio.cjs` and existing tests. Full browser interaction testing pending.

## v0.9: Local artwork and grouped navigation
Download your own Drive collection and extract it, then use Artwork > Select artwork folder in a browser supporting directory inputs. Images stay in session memory and object URLs are created on demand, revoked on unload; reselect after reload. No artwork bytes, fonts, Drive credentials or private IDs bundled. Account backups remain independent. Filename aliases match Agent full names and Mindscape variants. Transparent enemy sprite plus independent card/infobox category background; endgame defaults to Boss styling pending category review. Drive Disc artwork uses set ID, rank/slot/level separately. Sheet frame grid is explicit: default 1x1 displays whole file until confirmed. Duplicate keys reported rather than silently picked. Newborn Chain name mapped to user-supplied filename; encounter mechanics unchanged. UI has grouped navigation and Agent/equipment/material visuals. Run `node tests/artwork.cjs`; actual browser image decoding, folder picker and layout remain unverified. No artwork redistribution rights assumed.

## v0.10 alpha: first account-entry release
Quick roster setup changes ownership only, preserving existing builds. Agent form drafts survive in-session rerenders and navigation; Save Agent persists to localStorage, and closing with unsaved drafts triggers a browser warning. Artwork can optionally be copied into an IndexedDB pack and manually restored; quota and private browsing can prevent storage. The standalone app includes no game artwork, remote analytics, credentials or account data. See `docs/alpha-checklist.md` for first-run instructions and browser test checklist. Run `node scripts/test-all.cjs` for all Node tests. Browser verification remains pending; calculations and recommendations remain partial research previews.
