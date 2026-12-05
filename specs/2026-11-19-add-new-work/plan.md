# Plan: add-new-work
Requirements: ./requirements.md
Status: Approved

## Approach and decisions

Implement the walking skeleton backend with `rusqlite` (bundled SQLite) and `refinery` embedded migrations, exposing Tauri commands for author search, duplicate-title checking, and atomic work creation. On the frontend, build an accessible native `<dialog>` modal with a top bar, form validation, a Headless UI `Combobox` for author suggestions, a duplicate warning, and a success card.

**D1. Atomic `create_work` command** (approved 2026-12-05)
- **Chosen: Option A.** A single Tauri command validates the payload and, inside one SQLite transaction, finds or inserts the author, inserts the work, links them through `work_authors`, and returns the created summary.
- *Why:* all-or-nothing persistence and one IPC round-trip; no orphaned authors if work creation fails. Person lookup/insert stays private to this use case.

**D2. Author suggestions with Headless UI Combobox** (approved 2026-12-05)
- **Chosen: Option B, implemented with `@headlessui/react`.** Do not hand-roll a combobox.
- *Why:* correct ARIA wiring and keyboard navigation without maintaining that logic ourselves. The input stays free text, so submitting an unmatched name creates a new author. Components are unstyled, so `App.css` still controls appearance.
- *Trade-off:* one more runtime dependency (approved) and a slightly larger bundle.

**Dependencies** (approved 2026-12-05)
- Rust: `rusqlite` with the `bundled` feature, `refinery` with the `rusqlite` feature, `thiserror`.
- npm: `@headlessui/react` (2.2.x; supports React 19).
- Pin versions at implementation time to what is compatible with Tauri 2 and the current lockfile.

## Persistence

Initial database migration `V1__initial_schema.sql` under `src-tauri/migrations/` bringing in the core tables from `database/target-schema.sql`:
- `people`: `id`, `name`, `slug`, `created_at`
- `works`: `id`, `title`, `original_title`, `original_language`, `first_publication_year`, `slug`, `created_at`, `deleted_at`
- `work_authors`: `work_id`, `person_id` (composite primary key, foreign keys to `works` and `people`)

Data rules from `specs/tech-stack.md` applied:
- Applied via embedded `refinery` migrations on app launch.
- Database file at `app_data_dir()/noosphere.db` (identifier `com.marsz.noosphere`); create the directory if missing.
- Connection pragmas: `foreign_keys = ON`, `journal_mode = WAL`, `synchronous = NORMAL`.
- Soft delete support: `works` table includes `deleted_at TEXT`, queries filter `WHERE deleted_at IS NULL`.
- Timestamps: stored as ISO 8601 UTC text strings (`strftime('%Y-%m-%dT%H:%M:%fZ', 'now')`).
- `first_publication_year` is a signed `INTEGER`: negative means BCE (`-44` = 44 BCE), because the historical calendar has no year 0. CE values are capped at the current year when written; the current year comes from SQLite `strftime('%Y','now')` to avoid a date dependency.
- Slugs are generated from the trimmed title/name: lowercased Unicode letters and numbers joined by hyphens. On collision append `-2`, `-3`, ... until unique, inside the same transaction as the insert. Fall back to `work` / `person` when nothing usable remains (for example, punctuation-only input).
- Non-unique lookup indexes on `works(title COLLATE NOCASE)` and `people(name COLLATE NOCASE)`. Titles are intentionally not unique (R6 is a soft warning), and people may legitimately share a name.
- Author lookup, author search, and the duplicate-title check trim input and compare case-insensitively. SQLite `NOCASE` folds ASCII only; non-Latin case-insensitivity is a known limitation for a later feature.

## Affected files
- Create:
  - `src-tauri/migrations/V1__initial_schema.sql`
  - `src-tauri/src/error.rs`
  - `src-tauri/src/db/mod.rs`
  - `src-tauri/src/db/slug.rs`
  - `src-tauri/src/db/people.rs`
  - `src-tauri/src/db/works.rs`
  - `src-tauri/src/models/mod.rs`
  - `src-tauri/src/models/work.rs`
  - `src-tauri/src/models/person.rs`
  - `src-tauri/src/commands/mod.rs`
  - `src-tauri/src/commands/works.rs`
  - `src-tauri/src/commands/people.rs`
  - `src/components/TopBar.tsx`
  - `src/components/AddWorkModal.tsx`
  - `src/components/AuthorCombobox.tsx`
  - `src/components/WorkSuccessCard.tsx`
  - `src/hooks/useWorks.ts`
  - `src/types/work.ts`
  - `src/lib/formatYear.ts`
- Modify:
  - `src-tauri/Cargo.toml` (add rusqlite, refinery, thiserror)
  - `package.json` (add `@headlessui/react`)
  - `src-tauri/src/lib.rs` (DB state, migrations at startup, register commands)
  - `src/App.tsx` (mount TopBar, modal, success display; remove template UI)
  - `src/App.css` (modal, form, combobox and success-card styles)

## Tasks
1. Backend foundation
   - [ ] 1.1 Add approved dependencies and typed errors.
     Add `rusqlite` (`bundled`), `refinery` (`rusqlite` feature) and `thiserror` to `src-tauri/Cargo.toml`; add `@headlessui/react` to `package.json`. Create `src-tauri/src/error.rs` with an `AppError` enum that serializes to a user-facing message plus a loggable detail. Tests: `cargo check`, `npm run build`, and a unit test proving the error serializes without leaking internals as the display message. (supports E5)
   - [ ] 1.2 Initial schema migration.
     Add `V1__initial_schema.sql` with `people`, `works`, `work_authors`, timestamps, foreign keys and the NOCASE lookup indexes. Tests: refinery applies the migration to an in-memory database; the expected tables and indexes exist; a foreign-key violation is rejected. (supports R3, R5, R6, E4)
   - [ ] 1.3 Connection initialization and slug helper.
     Open `app_data_dir()/noosphere.db` (creating the directory), apply pragmas and run migrations; add the slugify + unique-suffix helper. Tests: pragmas hold on a temp-file database (WAL cannot be asserted on `:memory:`); `dune` collides to `dune-2`, then `dune-3`; punctuation-only input falls back safely. (supports R5, R6)
   - [ ] 1.4 Repository queries.
     Implement person lookup/insert, work insert, active duplicate-title check and author search with trimmed case-insensitive matching and escaped `LIKE` wildcards. Tests: new versus existing person, soft-deleted title ignored, case/whitespace matching, `%`/`_` treated literally, search limit and ordering. (supports R5, R6, E4)
2. Tauri commands
   - [ ] 2.1 `create_work` atomic command.
     Validate trimmed title/author and the signed year (reject `0`, `|year| > 9999`, CE after the current year); run person lookup/insert, work insert and link in one transaction; return the created summary. Tests: new author, linked existing author, rollback leaves no orphan person, every rejection case. (covers R3, R5, E1, E2, E5)
   - [ ] 2.2 Duplicate-title and author-search commands.
     Thin wrappers over the repository functions. Tests: case-insensitive trimmed match, deleted works excluded, suggestion ordering and limit. (covers R5, R6, E4)
3. Frontend
   - [ ] 3.1 Top bar and dialog shell.
     Add `TopBar` with a right-aligned "Add work" button and `AddWorkModal` using native `<dialog>` + `showModal()`, initial focus on Title, and closing via Esc, dismiss button and backdrop click. Backdrop detection uses an explicit JS click check on the dialog element; do not rely on the newer `closedby` attribute. Reset transient form state when the dialog closes. (covers R1, R2, E3)
   - [ ] 3.2 Form fields and client validation.
     Title, author slot, Original Title, Original Language, and a positive year input with a CE/BCE select. Trim fields; reject empty title/author, non-integer, `0`, BCE outside 1–9999, and CE after the current year; show inline messages and never submit invalid data. (covers R3, R4, E1, E2)
   - [ ] 3.3 Author combobox.
     Use `@headlessui/react` `Combobox` with debounced `search_authors`; keep typed text usable as a new author; show loading and no-match states; ignore stale responses; a search failure must not block creation. (covers R5)
   - [ ] 3.4 Duplicate-title warning.
     Debounced `check_duplicate_work_title` on title changes; show a non-blocking notice that never disables submit; clear it when the title is empty. (covers R6, E4)
   - [ ] 3.5 Success card.
     Show title, author and year formatted with its era (`44 BCE`) after creation. "Add another work" resets the form and keeps the dialog open; "Done" closes it. (covers R7)
   - [ ] 3.6 Wire the app and verify.
     Mount TopBar, modal and success state in `App.tsx`, remove the template UI, add styles, then run `npx tsc --noEmit`, `npm run build`, `cargo check`, `cargo test` and report real output. (covers R1–R7 end to end)

## Manual checks
1. Run `npm run tauri dev`. Expected: top bar with "Add work" aligned to the right (R1).
2. Click "Add work". Expected: modal opens with focus in the Title field (R2).
3. Submit empty, then whitespace-only title/author. Expected: inline required errors; nothing is written (R3, E1).
4. Enter a year with letters, then `0`, then a CE year after the current year. Expected: each is rejected with a clear message; BCE `44` is accepted through the era selector (E2).
5. Type part of an existing author name. Expected: matching suggestions; selecting one links it; typing a new name and submitting creates the author (R5).
6. Submit a valid work with Original Title and Original Language filled. Expected: success card shows title, author and year (`44 BCE` when applicable); `sqlite3` inspection confirms the optional fields and signed year (R4, R7).
7. Click "Add another work", retype the same title with different casing/trailing spaces. Expected: non-blocking duplicate warning; submitting anyway succeeds (R6).
8. Close with Esc, the dismiss button and a backdrop click. Expected: it closes each time and reopening shows no partial form data (E3).
9. If `sqlite3` is available, open `~/.local/share/com.marsz.noosphere/noosphere.db`, run `BEGIN EXCLUSIVE;` and leave the shell open, then submit a valid work. Expected: after the busy timeout an error banner appears and typed inputs are preserved; finish with `ROLLBACK;` (E5).

## Concepts likely new to the user
- `refinery` embedded compile-time migrations in Rust, run against the app's SQLite file at startup.
- Tauri 2 `State` with `Mutex<Connection>` and `app_data_dir()`.
- `thiserror` enums serialized into Tauri command errors.
- Signed years for BCE, and why there is no year 0.
- Headless UI `Combobox`: accessible ARIA/keyboard behavior without hand-rolled state.
- SQLite `COLLATE NOCASE` and escaping `LIKE` wildcards.

## Rules check
Compliance with `specs/tech-stack.md`:
- Tauri commands validate input and delegate to `src-tauri/src/db/`; no business logic in handlers (Rules 1 & 2).
- Frontend interacts solely via `invoke()` without direct FS/DB access (Rules 1 & 3).
- Pragmas, ISO 8601 UTC timestamps, soft-delete filtering and migration immutability applied (Data rules).
- New dependencies approved 2026-12-05: `rusqlite`, `refinery`, `thiserror`, `@headlessui/react` (Rule 4).
- Known limitations: `COLLATE NOCASE` folds ASCII only; WAL cannot be asserted on `:memory:` test databases.
- Conflicts found: none.

## What I learned
- (filled during feature-validate)
