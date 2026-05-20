# AGENTS.md

## Cursor Cloud specific instructions

This project has two development surfaces: a **Mintlify documentation site** (`docs/`) and a **Python reference library** (`skills-ref/`). No databases, Docker, or external services are required.

### Services

| Service | Directory | Start command | URL |
|---|---|---|---|
| Docs dev server | `docs/` | `npm run dev` (from repo root) or `cd docs && npx mint dev` | http://localhost:3000 |
| Python ref library | `skills-ref/` | N/A (CLI tool, no server) | N/A |

### skills-ref (Python)

- Requires Python >= 3.11 and `uv` (installed to `~/.local/bin`).
- Lint: `cd skills-ref && uv run ruff check . && uv run ruff format --check .`
- Test: `cd skills-ref && uv run pytest`
- See `skills-ref/CLAUDE.md` for additional details.

### Docs site (Mintlify)

- Requires Node.js and the `mint` CLI (`npm i -g mint`).
- Dev server: `npm run dev` from repo root, or `cd docs && npx mint dev`.
- Preview at http://localhost:3000.
- The `mint dev` command may emit a `[ResponseAborted: ]` error on startup; this is benign and the server still works.
- Navigation structure is defined in `docs/docs.json`.
- See `docs/CLAUDE.md` for additional details.
