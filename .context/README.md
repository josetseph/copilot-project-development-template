# .context/ — Living Codebase Documentation

This directory is the **source of truth** for the current state of this codebase. It is read by the `context-reader` agent before any plan is formulated, updated by the `context-updater` agent after every significant implementation, and used by the `docs-updater` agent to keep human-facing documentation current.

## Files

| File | Purpose |
|------|---------|
| `architecture.md` | Tech stack, system design, major components |
| `structure.md` | Directory map and what each file/folder does |
| `features.md` | Feature inventory with descriptions |
| `decisions.md` | Key decisions and rationale (append-only) |
| `changelog.md` | Chronological log of major changes (newest first) |

## Rules

- **Read before planning**: Always invoke `context-reader` before formulating any plan.
- **Update after implementing**: Always invoke `context-updater` after every significant change.
- `decisions.md` is **append-only** — never delete or modify past entries, only add new ones.
- `changelog.md` is **newest-first** — new entries go at the top.
