# Herold - Agent Guidelines

## Project

Voice-based task dispatcher for local AI agents. Laravel 13 monolith with Inertia.js + Vue 3 + Vuetify 4. See `docs/spec/` for the full specification (Siedersleben building blocks, index in `docs/spec/README.md`), `DESIGN.md` for UI design guidelines, and `docs/arch/A09-architekturentscheidungen.md` for ADRs.

## Stack

| Component | Version | Notes |
|-----------|---------|-------|
| Laravel | 13.4.x | HTTP client used behind the application-owned AI adapter |
| PHP | 8.5 | Docker image: `php:8.5-apache` |
| Composer | 2.8.x | Build image; production artefact includes `vendor/` |
| Vue.js | 3.5.x | Composition API |
| TypeScript | Vite-transpiled source | No standalone TypeScript compiler is pinned |
| Vuetify | 4.x | MD3, CSS Cascade Layers |
| Inertia.js | 3.x | Laravel + Vue adapters |
| Vite | 8.x | Rolldown bundler (Rust) |
| Node.js | 24 LTS | Build only, not runtime |
| SQLite | 3.51.x | |
| AI client | Laravel HTTP client | Provider details confined to `AIService`; see ADR-007 |
| TOTP (home-rolled) | — | `users.totp_secret` (encrypted) + `users.totp_confirmed_at` |

## Architecture

- **Backend:** Laravel 13 monolith handling web routes, session auth, and processing orchestration.
- **Frontend:** Inertia.js + Vue 3 + Vuetify as the browser UI layer.
- **Persistence:** SQLite for application data (notes, states, metadata, outbound issue references) plus local file storage for uploaded audio.
- **AI integration:** OpenAI APIs are called through the application-owned `AIService` adapter using Laravel's HTTP client; behavior is driven by configured message types and prompts.
- **Ticket target:** GitHub Issues as external sink (one-way push only). No local issue lifecycle management and no agent control API.
- **Operations:** Migrations are executed manually via SSH (`php artisan migrate --force`), never during the HTTP request path.

### Processing pipeline (synchronous request flow)

1. **Record:** User uploads audio with metadata; the note is stored with status `recorded`.
2. **Process:** User starts processing; backend transcribes audio, derives structured note content, then sets status `processed`.
3. **Review & send:** User can edit the generated content; backend sanitizes markdown, creates a GitHub issue, stores issue reference data, then sets status `sent`.

## Development Environment

- Everything runs in Docker (`docker compose up -d`)
- No local PHP/Node required
- Laravel commands: `docker compose exec app php artisan <command>`
- SQLite database, persisted via Docker volume

## Production Environment (Shared Hosting)

- PHP 8.5 runs natively (no Docker)
- Apache with DocumentRoot pointing to `public/`
- Deployment via FTP/TLS upload (GitHub Actions workflow on release tag)
- Limited SSH access: PHP 8.5 available, `crontab` blocked
- HTTPS provided by hosting provider (required for MediaRecorder API)
- SQLite database file on server — never overwritten by deployment
- `.env` with production values — manually placed, never overwritten

## Documentation

- **Diagrams:** PlantUML sources live in `docs/spec/diagrams/` (spec-level, implementation-free) and `docs/arch/diagrams/` (architecture-level, implementation-bound); generated PNGs land in the sibling `diagrams-png/` next to each source directory. When changing the database schema (migrations, models, enums), update `docs/arch/diagrams/relational-datamodel.plantuml`. Regenerate all PNGs with `./scripts/generate-diagrams.sh`.
- **Specification is implementation-free:** Files under `docs/spec/` describe **what** the system does and **why**. No code-level implementation details belong there — no file paths (e.g. `config/herold.php`), no class or method names, no concrete library/framework APIs (e.g. `MediaRecorder`), no codec/format specifics (e.g. `WebM/Opus`), no internal data formats (e.g. raw JSON shapes), no SQL, no migration steps. Reference product names of *neighbouring systems* (OpenAI Whisper, GitHub Issues) and of the *host-given runtime* (Apache, PHP) is permitted because they are spec-level constraints declared in P1/P2. Frameworks, libraries, and other technology choices are architecture decisions and stay out of the spec. Implementation choices live in `docs/arch/` (ADRs) and in code/comments.
- **Spec stays in sync with code:** Any code change must keep the specification (`docs/spec/`) and architecture documentation (`docs/arch/`) current. Before implementing a non-trivial change, identify which spec/arch blocks are affected (e.g. data model change → D1 + datamodel diagram; new use case → F2; new neighbouring system → P2 + S1; new constraint → P1; new NFR → N1) and include those updates in the same change set. Plan the documentation impact *before* writing code, not after.

## Language

- **User communication:** German (Deutsch)
- **Code, comments, variable names:** English
- **Documentation under `docs/` (spec, arc42 architecture incl. ADRs, diagrams) and the detailed ADR variant comparisons under `adr/`:** German. Identifiers (UC-/NFR-/CON-/ADR-IDs, data type names, code names) and quoted UI text stay unchanged/English.
- **Root-level Markdown files (`README.md`, `DESIGN.md`, `AGENTS.md`, `FTP_DEPLOYMENT.md`, release letters):** English
- **UI text (labels, buttons, messages):** English
- **Git commits:** conventional commit messages in English
