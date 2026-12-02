# Tech Stack

## Stack

| Layer | Technology | Why |
|---|---|---|
| Desktop runtime | **Tauri 2** (Rust) | Native performance, small binary, local filesystem access, SQLite embedding. |
| Frontend | **React 19 + TypeScript** | Component model, strict types, large ecosystem. |
| Bundler | **Vite 7** | Fast HMR, first-class Tauri integration. |
| Database | **SQLite** via `rusqlite` | Local-first, single-file, zero-config. |
| Migrations | **refinery** (embedded) | Compile-time embedded SQL migrations in Rust. |

## Architecture rules (never violate)

1. **Tauri commands are the only bridge.** The frontend never touches the filesystem or database directly — all data flows through `#[tauri::command]` functions.
2. **One Tauri command per use case.** Commands are thin: validate input, call a domain function, return a result. No business logic in the command handler itself.
3. **Frontend is presentation only.** React components fetch data via `invoke()`, display it, and send user actions back. No data transformation beyond display formatting.
4. **No new dependencies without explicit approval.**

## Data rules

- **Source of truth:** The applied migration files under `src-tauri/migrations/`. Whatever has been migrated is the real schema.
- **Design reference:** [`database/target-schema.sql`](file:///home/marsz/Documents/noosphere/database/target-schema.sql) is a design goal showing the intended final shape of the database. It is not executed and may be revised as features are built. `database/schema.dbml.deprecated` is deprecated reference only.
- **Migrations:** SQL files under `src-tauri/migrations/`, applied by `refinery` at startup. Past migrations are immutable — schema changes go into new migration files. Each feature spec decides which tables/columns from `target-schema.sql` to bring in.
- **Soft deletes:** Tables with a `deleted_at` column (`works`, `volumes`, `copies`, `work_notes`, `person_notes`) are never physically deleted with `DELETE`. Set `deleted_at` instead. All read queries filter with `WHERE deleted_at IS NULL`.
- **Timestamps:** Stored as ISO 8601 text (`strftime('%Y-%m-%dT%H:%M:%fZ', 'now')`). Always UTC.
- **Connection pragmas:** Every connection enforces `foreign_keys = ON`, `journal_mode = WAL`, `synchronous = NORMAL`.
