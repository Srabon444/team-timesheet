# CLAUDE.md — repo map & working notes

Two products in one repo, both track daily per-project time and auto-fill the
Techzu **Fillout** timesheet form (`https://techzu.fillout.com/t/uhz6TddCX2us`):

| Product | Lives on | Stack | Detail doc |
|---|---|---|---|
| Chrome extension | `master` (root files) | vanilla JS, MV3 | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Desktop app (Linux/Win/mac) | `desktop-linux` / `desktop-windows` / `desktop-mac` (in `desktop/`) | Tauri 2 + Svelte 5 | [desktop/ARCHITECTURE.md](desktop/ARCHITECTURE.md) |
| Android app | `desktop-android` (in `desktop/`) | Tauri 2 mobile | same as desktop |

Desktop branches also still carry the extension's root files (they branched
off `master`); only `desktop/` differs meaningfully between them.

## Branch / release model

- **Extension** changes → `master`.
- **Desktop** changes → land on `desktop-linux`, then propagate to
  `desktop-windows` / `desktop-mac` (cherry-pick the changed `desktop/…`
  files so each branch keeps its own `.github/workflows/release-*.yml`; a
  full merge would drag the wrong release workflow across).
- **Releases are automatic**: any push touching `desktop/**` on a
  `desktop-*` branch runs `release-<os>.yml`, which builds on the matching
  OS runner, publishes a GitHub Release named `v0.0.<run_number>`, and
  deletes every older release+tag for that OS (keep-latest-only). Tags are
  `<os>-v0.0.N` (prefix kept for the cleanup filter + uniqueness).

## Shared domain facts (identical in both codebases)

- `PROJECTS`/`CATEGORIES` (extension: `DEFAULT_PROJECTS`/`DEFAULT_CATEGORIES`)
  are just the fallback shown before the first fetch — a "Fetch projects &
  categories" button (Settings) pulls the live lists from the form and
  overrides them (`S.projects`/`S.categories`, `app.data.projects`/
  `app.data.categories`), so they drift with the form instead of going stale.
  Per-project/per-category color maps (`projectColor`/`categoryColor`) have a
  fallback color for anything not in the map, so new/renamed projects still
  render.
- The form's **Name** list is not in the DOM — it's parsed from the main
  form HTML's `__NEXT_DATA__` JSON (`parseNames`/`fetchNames`), fetched over
  HTTP, sorted. **Project/Category** are parsed the same way but from the
  "Create entry" **subform**'s `__NEXT_DATA__` (a different Fillout form,
  embedded as the entry-creation iframe) — kept in the form's native order
  (not sorted), since it ends with a catch-all "Others".
- **Fillout automation** (both products): the "Create" entry subform is an
  iframe. Fields are **react-select** — selected by typing the value into
  `input[role=combobox]` + a synthetic `Enter` (works with untrusted
  events). Only the iframe's own **Submit** is ever clicked; the main form's
  final Submit is always left for the human.
- Two hard-won gotchas, preserved in both: (1) **reload-first** — the form
  tab/window must fully load, visibly reload, *then* receive the fill script
  (skipping this silently drops the Name selection); (2) **entries-list
  race** — after a subform submit, wait for the new entry's text to actually
  appear before clicking Create again.
- **No-duplicate**: each entry carries a `submitted` flag; a second Final
  Submit only sends entries not yet marked.

## Data models

- **Extension** (`chrome.storage.local`): today's entries in `entries[]`,
  past days archived in `history{ date: entries[] }`, `timer{activeId,
  startedAt}`, plus `name/names/lastProject/lastCategory/dailyLimitHours/
  confirmBeforeDelete/theme/warnedDate/draft/date`. Every change goes through
  `TTData.withData` (data.js) — never write these keys from `S`.
- **Desktop** (`app_data_dir/data.json`, atomic write + `data.json.bak`):
  unified `days{ date: entries[] }`, `timer{activeId, startedAt, date}`, same
  scalar settings. Activity log (`activity.log`) and recovery points
  (`recovery/`) are separate files in the same folder.
- **Both** (sync v2, `sync-core.js`, identical in both codebases): entry
  `{id, project, category, description, accSec, submitted, updatedAt,
  updatedBy}`; `deletedEntries{id: at}`, `deletedBy`, `submittedDays{date:
  {at, method|null, by}}`, `clock`, `deviceId`. See ARCHITECTURE.md "Sync v2".
- **Transfer bridge**: export/import the envelope `{app:"team-timesheet", v:2,
  exportedAt, name, deviceId, days, deletedEntries, submittedDays, ...}`
  (v1 still imports). Import/restore only ever adds tasks the user ticks.

## Commands

```bash
# Extension (root, master)
npm test                       # node test/smoke.js (jsdom, must print "SMOKE: ALL PASS")
npm run pack                   # Chrome Web Store zip → ../timesheet-extension-v<ver>.zip (see docs/store-listing.md)

# Desktop (desktop/ on desktop-* branches)
cd desktop
npm test                       # vitest (24 tests)
npm run build                  # vite build (frontend only)
npm run tauri dev              # live app  (needs Rust + system deps, see desktop/README.md)
npm run tauri build            # installers
(cd src-tauri && cargo check)  # Rust typecheck
```

## Conventions

- Match surrounding style; comments explain *why* (esp. the automation
  gotchas above — don't "simplify" them away).
- **Web Store**: upload only the zip from `npm run pack` (it strips the manifest `key`, which the
  store rejects); bump `version` per upload. The privacy policy lives in `docs/privacy-policy.md`
  and is mirrored in `gh-pages/index.html` (served at ashrafulsh.github.io/team-timesheet/).
- No AI co-author trailer in commits/PRs.
- Keep `desktop/README.md` short and copy-pasteable.
- Update this file + the relevant ARCHITECTURE.md whenever structure changes.
