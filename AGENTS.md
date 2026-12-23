# AGENTS.md - OpenCode Cheat Sheet

## Current Shape

- The product is the README single page: progressive levels (Level 1 ->
  Level 5), quick-reference tables, `<details>` sections, and command
  lookups aligned against the live OpenCode CLI.
- `skills/<name>/` holds on-disk reusable capabilities as `SKILL.md` files
  (mcp-setup, plan-mode, session-management).
- `assets/` holds the sheet imagery; `.github/workflows/security-scan.yml`
  is the CI gate (shared org-level scan, Trivy by default).
- Community surface: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`.
- The sheet is a reference for **OpenCode v2** (`npm @opencode/cli`). v1
  commands (`agent`, `attach`, `web`, `github`, `pr`, `db`, top-level
  `export`/`import`, `providers`) are documented only as migration notes.
- Pre-rewrite leftovers are pruned; use Git history for legacy reference.

## Key Sections

| To understand... | Read |
|---|---|
| The sheet: levels, commands, examples | `README.md` |
| On-disk skills and how to invoke them | `skills/` |
| Contribution flow and standards | `CONTRIBUTING.md` |
| Official OpenCode truth | [opencode.ai/v2/docs](https://opencode.ai/v2/docs/) |
| Security gate behavior | `.github/workflows/security-scan.yml` |

Lost in the woods? Start with `README.md` for *what the sheet covers*, then
`CONTRIBUTING.md` for *how changes land*.

## Branch Strategy

- `develop` is the default base for PRs and the integration branch.
- Every change traces: topic branch off `develop`, merge into `develop`,
  then merge `develop` into `main`.
- Never open a PR directly from a topic branch to `main`. This keeps
  `develop` as the integration branch and makes contribution easy to follow.

## CI

- Security scan runs on pushes and PRs against `main` and `develop`
  (org-level reusable workflow); gate failures block merges.

## Rules

- Accuracy first: verify commands with `opencode --help` and the live v2 docs
  at opencode.ai/v2/docs before documenting. Note that `opencode.ai/docs`
  still serves the v1 documentation for some pages, so confirm the version
  a page describes before trusting it.
- Maintain consistent formatting with collapsible `<details>` sections;
  minimal emojis, used for structure, not decoration.
- Update the "Last updated" date in the README with each change batch.
- One change per commit; stop and explain before major restructuring; do not
  bundle unrelated work into the same commit.

## Design Principles

- **POLA** - behavior must not astonish: verified flags, current commands,
  no invented workflows; Beta gaps are labeled as such.
- **DRY** - the README is the single source of truth; for depth, link to
  official docs instead of restating them.
- **KISS** - a scannable reference beats exhaustive prose; when in doubt,
  delete a section before adding one.
- **DIP** - depend on the official documentation contract, never on
  hearsay; this sheet is a guide to sources, not a replacement for them.
