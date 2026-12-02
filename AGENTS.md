# Project Rules

- Follow the SDD workflow: `sdd-constitution` → `feature-spec` → `feature-implement` → `feature-validate` → `replan`.
- Write production code only inside `feature-implement` with an approved `requirements.md` and `plan.md`.
- During implementation, load only `specs/tech-stack.md` and the active `plan.md`.
- Architecture and data rules live in `specs/tech-stack.md`.

## Conventions
- **Language / style:** All-English policy (code, docs, UI copy, error messages, commit messages). TypeScript strict mode (`strict: true`, `noUnusedLocals`, `noUnusedParameters`, no `any` without a comment explaining why). Rust follows `clippy` defaults.
- **Naming:** `snake_case` in Rust and SQL, `camelCase` in TypeScript. Database columns match `src-tauri/migrations/` exactly.
- **Error handling:** Rust functions return `Result<T, E>` using `thiserror` for typed errors exposed to the frontend. Tauri commands map errors to serializable types; frontend shows user-friendly messages and logs raw errors to the console.
- **Folder layout:**
  - Frontend (`src/`): `components/` (reusable UI), `pages/` (top-level views), `hooks/` (custom React hooks & Tauri invoke wrappers), `types/` (shared TypeScript types), `lib/` (utilities).
  - Backend (`src-tauri/`): `src/main.rs` (entry point), `src/lib.rs` (Tauri builder), `src/commands/` (command handlers, one file per domain), `src/db/` (connection, migrations, queries), `src/models/` (domain structs), `migrations/` (refinery SQL files).

## Verification commands
| Command | Run from | Status |
|---|---|---|
| `npx tsc --noEmit` | project root | works |
| `npm run build` | project root | works (frontend only) |
| `cargo check` | `src-tauri/` | works |
| `cargo test` | `src-tauri/` | works (no tests yet) |
| `cargo clippy` | `src-tauri/` | to configure |
| `npm run tauri build` | project root | to verify |

## Git (defaults, edit freely)
- Never work on the default branch. Use `feat/<story>` or `docs/<name>`.
- Merge via PR if a remote exists, otherwise local merge, only after validation passes.
