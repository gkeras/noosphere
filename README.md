# Noosphere

Noosphere is a local-first personal library and knowledge management system centered around intellectual works. It unifies physical copies, digital files, notes, authors, and external resources into a single coherent application so that knowledge is organized around *works*, not scattered across tools.

---

## Core Domain Concepts

- **Work:** An intellectual creation (e.g., *Meditations*, *The Republic*). The central entity everything else connects to.
- **Volume:** A published edition containing one or more works (e.g., "Penguin Meditations", "Gredos Complete Plato").
- **Copy:** A specific owned instance of a volume — physical book, PDF, EPUB. Tracks format, condition, shelf location, file path, and reading status.
- **Person:** An author, translator, editor, or contributor linked to works and volumes through roles.
- **Note:** A Markdown document (note, quote, or summary) attached to a work or person, stored as a file on the local filesystem.

---

## Guiding Principles

1. **Work-centric, not file-centric:** The work is the primary object; volumes and copies are secondary.
2. **Local-first:** All data lives on the user's machine with SQLite and Markdown files. Cloud is out of scope.
3. **User owns the data:** No proprietary formats, no vendor lock-in.
4. **Simplicity over features:** Ship clean vertical slices without feature creep.
5. **Spec before code:** Developed following Spec-Driven Development (SDD) principles.

---

## Tech Stack

- **Desktop runtime:** [Tauri 2](https://tauri.app/) (Rust)
- **Frontend:** React 19 + TypeScript
- **Bundler:** Vite 7
- **Database:** SQLite via [`rusqlite`](https://github.com/rusqlite/rusqlite)
- **Migrations:** [`refinery`](https://github.com/rust-db/refinery) (compile-time embedded SQL migrations in Rust)

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+) & `npm`
- [Rust toolchain](https://rustup.rs/) (stable `cargo`, `rustc`)
- Platform-specific Tauri dependencies (see [Tauri Prerequisites](https://v2.tauri.app/start/prerequisites/))

### Development

Install frontend dependencies:
```bash
npm install
```

Run in development mode (spawns Vite dev server and Tauri desktop window):
```bash
npm run tauri dev
```

### Verification & Checks

```bash
# Frontend type check
npx tsc --noEmit

# Frontend production build
npm run build

# Rust backend checks
cargo check --manifest-path src-tauri/Cargo.toml
cargo test --manifest-path src-tauri/Cargo.toml
```

---

## Project Structure & Specs

- `specs/mission.md` — Core vision, audience, principles, and v1 scope.
- `specs/tech-stack.md` — Architectural rules, data rules, conventions, and verification setup.
- `specs/roadmap.md` — Spec-Driven Development roadmap and user stories.
- `src/` — React frontend application.
- `src-tauri/` — Rust backend (Tauri commands, SQLite database, migrations).
