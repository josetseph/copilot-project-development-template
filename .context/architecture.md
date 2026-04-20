# Architecture

## Type

Meta-repository — no runtime application. This is a standards and tooling template.

## Purpose

Defines and packages coding conventions, workflows, and rules to be applied across all projects via GitHub Copilot customization primitives.

## Components

| Component | Description |
|-----------|-------------|
| `copilot-instructions.md` | Always-on global instructions injected into every Copilot session |
| `.instructions.md` files | Scoped rules applied to specific file patterns via `applyTo` |
| `.prompt.md` files | Reusable, manually-invoked task templates |
| `.agent.md` files | Custom agent personas with specific tools and behaviors |
| `SKILL.md` files | On-demand domain knowledge packages loaded lazily |
| Hooks (`.json`) | Deterministic lifecycle automation (pre/post tool, compaction, etc.) |
| `.context/` directory | Living documentation — source of truth for current codebase state |

## Active Agents

| Agent | Role |
|-------|------|
| `pr-comment-addresser` | Fetches unresolved PR threads, validates each suggestion before applying, runs tests, reports changes/skips |
| `context-reader` | Read-only; synthesizes `.context/` + codebase into pre-plan context |
| `planner` | Read-only; converts context-reader output + task into a concrete, numbered implementation plan |
| `context-updater` | Updates `.context/` files after every significant implementation |
| `docs-updater` | Updates all human-facing `.md` files after every significant implementation |
| `log-inspector` | Finds all log files, reads them, cross-references source code, reports findings |
| `code-reviewer` | Reviews implementation: auto-format, lint, test, plan compliance, consistency, security |

## Active Instructions

| File | Scope | Rule |
|------|-------|------|
| `gitignored-files.instructions.md` | `**` | Verify file existence via `find`/`ls` before declaring absence |
| `python-venv.instructions.md` | `**` | Discover and activate venv before any Python command; ban absolute venv paths |
| `package-versions.instructions.md` | `**` | Check latest stable version before installing any package; reject pre-releases |
| `git-conventions.instructions.md` | `**` | Conventional Commits format, branch naming, atomic commits, PR standards |
| `pre-commit-hooks.instructions.md` | `**` | husky+lint-staged (Node) or pre-commit (Python/Go) with secret scanning on every project |
| `secrets-discipline.instructions.md` | `**` | `.env.example` required; no secrets in source; secure generation; accidental-commit response |
| `logging-standards.instructions.md` | `**` | Structured JSON logs, log levels, never log PII/secrets, request tracing |
| `adr-standards.instructions.md` | `**` | When/how to write ADRs; `.context/adr/` location; status lifecycle |
| `testing-standards.instructions.md` | `**` | 80% coverage minimum; mock at boundaries only; naming convention; anti-patterns |
| `api-design.instructions.md` | `**` | REST naming, versioning from day one, HTTP semantics, status codes, consistent error shape |
| `accessibility.instructions.md` | `**/*.{tsx,jsx,html,vue,svelte}` | WCAG 2.1 AA; semantic HTML; contrast; keyboard nav; ARIA; form labels |
| `cicd-standards.instructions.md` | `**` | 5 ordered pipeline gates; no local deploys; branch protection; caching; staging→production |
