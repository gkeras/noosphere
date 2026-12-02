# Plan: add-new-work
Requirements: ./requirements.md
Status: Draft

## Approach and decisions

Implement the walking skeleton backend for SQLite bootstrapping with `rusqlite` and `refinery` migrations, exposing Tauri commands for author searching, duplicate title checking, and atomic work creation. On the frontend, build an accessible native `<dialog>` modal with a top bar, form validation, author suggestions, duplicate warning, and a success card.

**D1. Backend author creation & linking strategy** (pending user)
- **Option A (Atomic creation command):** A single Tauri command `create_work(payload)` handles author lookup/insertion and work creation in one SQLite transaction. If the author exists, it links their ID; if not, it inserts into `people` and links.
  - *Trade-offs:* Atomic all-or-nothing database transaction, one IPC round-trip, prevents orphaned authors if work creation fails. Slightly less generic backend commands.
- **Option B (Two-step client-orchestrated flow):** Separate commands `find_or_create_person(name)` and `create_work(payload, person_id)`.
  - *Trade-offs:* Reusable standalone person commands; but requires multiple IPC round-trips and requires client handling if the person is created but work creation subsequently fails.

**D2. Author suggestion UI control** (pending user)
- **Option A (Native HTML5 `<datalist>`):** Pair the author `<input>` with `<datalist id="author-list">` populated from an author search query.
  - *Trade-offs:* Zero extra dependencies, native keyboard navigation, full accessibility out of the box per modern web guidance. Styling of dropdown menu options is browser-controlled.
- **Option B (Custom React Combobox):** Custom dropdown overlay rendered below the author input.
  - *Trade-offs:* Full CSS control over the dropdown appearance; requires manual ARIA wiring (`aria-expanded`, `aria-activedescendant`) and custom keyboard navigation logic.

## Persistence

Initial database migration `V1__initial_schema.sql` under `src-tauri/migrations/` bringing in the core tables from `database/target-schema.sql`:
- `people`: `id`, `name`, `slug`, `created_at`
- `works`: `id`, `title`, `original_title`, `original_language`, `first_publication_year`, `slug`, `created_at`, `deleted_at`
- `work_authors`: `work_id`, `person_id` (composite primary key, foreign keys to `works` and `people`)

Data rules from `specs/tech-stack.md` applied:
- Applied via embedded `refinery` migrations on app launch.
- Connection pragmas: `foreign_keys = ON`, `journal_mode = WAL`, `synchronous = NORMAL`.
- Soft delete support: `works` table includes `deleted_at TEXT`, queries filter `WHERE deleted_at IS NULL`.
- Timestamps: Stored as ISO 8601 UTC text strings (`strftime('%Y-%m-%dT%H:%M:%fZ', 'now')`).

## Affected files
- Create:
  - `src-tauri/migrations/V1__initial_schema.sql`
  - `src-tauri/src/db/mod.rs`
  - `src-tauri/src/models/work.rs`
  - `src-tauri/src/models/person.rs`
  - `src-tauri/src/commands/works.rs`
  - `src-tauri/src/commands/people.rs`
  - `src/components/TopBar.tsx`
  - `src/components/AddWorkModal.tsx`
  - `src/components/WorkSuccessCard.tsx`
  - `src/hooks/useWorks.ts`
  - `src/types/work.ts`
- Modify:
  - `src-tauri/Cargo.toml` (ensure rusqlite & refinery dependencies/features configured)
  - `src-tauri/src/lib.rs` (initialize DB state, run migrations, register commands)
  - `src/App.tsx` (mount TopBar, modal, and success display)
  - `src/App.css` (modal and form styles following modern web guidance)

## Tasks
1. Database & backend foundation
   - [ ] 1.1 Add initial schema migration (`V1__initial_schema.sql`) for `works`, `people`, and `work_authors`. Tests: migration runs successfully in memory during `cargo test` (foundation for R3, R5, R6, E4).
   - [ ] 1.2 Implement DB connection initialization, connection pragmas, and repository functions in `src-tauri/src/db/`. Tests: unit tests for insert, duplicate check, and author lookup (covers R5, R6, E4).
2. Tauri commands
   - [ ] 2.1 Implement `create_work`, `check_duplicate_work_title`, and `search_authors` Tauri commands. Tests: backend tests verify payload validation, transaction atomicity, and soft-delete filtering (covers R3, R5, R6, E1, E2, E4, E5).
3. Frontend UI components
   - [ ] 3.1 Build `TopBar` and `AddWorkModal` using native `<dialog>` with `closedby="any"` light-dismiss and overscroll containment (covers R1, R2, E3).
   - [ ] 3.2 Build work creation form with required Title & Author, optional fields, author lookup, and duplicate title warning banner (covers R3, R4, R5, R6, E1, E2, E5).
   - [ ] 3.3 Build `WorkSuccessCard` displaying the created work details with action to add another work or close (covers R7).
   - [ ] 3.4 Wire full end-to-end flow in `App.tsx` and run verification suite (`npx tsc --noEmit`, `npm run build`, `cargo check`, `cargo test`).

## Manual checks
1. Launch app with `npm run tauri dev`. Expected result: top bar is rendered with "Add work" button on the right (covers R1).
2. Click "Add work". Expected result: `<dialog>` opens as modal with focus in Title field (covers R2).
3. Attempt to submit empty form. Expected result: validation flags Title and Author as required and halts submission (covers R3, E1).
4. Type an author name that does not exist and submit a valid title. Expected result: success card appears with work and author details (covers R5, R7).
5. Click "Add another work" and type the same title again. Expected result: duplicate warning alert appears before submitting (covers R6).
6. Submit despite the warning. Expected result: work is created successfully (covers R6, R7).
7. Press `Esc` or click outside the dialog backdrop. Expected result: modal closes and existing data is untouched (covers E3).

## Concepts likely new to the user
- `refinery` embedded compile-time migrations in Rust.
- Tauri 2 state management (`tauri::State` with `Mutex<Connection>`).
- Native HTML `<dialog>` with `showModal()` and `:modal` CSS overscroll containment.

## Rules check
Compliance with `specs/tech-stack.md`:
- Tauri commands are thin wrappers delegating to DB domain functions (Rule 1 & 2).
- Frontend interacts solely via `invoke()` without direct FS/DB access (Rule 1 & 3).
- SQLite pragmas and ISO 8601 UTC timestamps adhered to.
- Conflicts found: None (note: `rusqlite` and `refinery` need to be added to `src-tauri/Cargo.toml` with user approval per Rule 4 before implementation).

## What I learned
- (filled during feature-validate)
