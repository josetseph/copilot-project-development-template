# Copilot Project Development Template

A GitHub Copilot customization template that packages coding standards, workflows, and rules into reusable primitives — ready to drop into any project.

## What's included

| Primitive | Location | Purpose |
|-----------|----------|---------|
| Global instructions | `.github/copilot-instructions.md` | Always-on rules injected into every Copilot session |
| Scoped instructions | `.github/instructions/*.instructions.md` | Rules applied only to matching file patterns (`applyTo`) |
| Reusable prompts | `.github/prompts/*.prompt.md` | Manually-invoked task templates (e.g. scaffold a new project) |
| Agent modes | `.github/agents/*.agent.md` | Custom subagent personas with specific tools and behaviors |
| Lifecycle hooks | `.github/hooks/*.json` | Deterministic automation at Copilot lifecycle events |
| Living docs scaffold | `.context/` | Source-of-truth documentation kept in sync by agents |

## Coding standards covered

- **Git conventions** — Conventional Commits, branch naming, atomic commits, PR format
- **API design** — REST resource naming, versioning, HTTP semantics, status codes, error shapes, pagination
- **Testing** — 80% coverage floor, mock-at-boundaries discipline, naming conventions, anti-patterns
- **Secrets discipline** — `.env.example` contract, secure secret generation, accidental-commit response
- **Logging** — structured JSON, log levels, never-log-PII rules, request tracing, recommended libraries
- **CI/CD** — 5 ordered pipeline gates, no local deploys, branch protection, caching, staging → production
- **Pre-commit hooks** — husky + lint-staged (Node), pre-commit (Python/Go), secret scanning on every project
- **Package versions** — always verify latest stable before installing; reject pre-releases
- **ADR standards** — when to write one, file naming, status lifecycle, integration with `decisions.md`
- **Accessibility** — WCAG 2.1 AA, semantic HTML, keyboard navigation, ARIA (scoped to UI file types)
- **Python venv** — discover and activate venv before any Python command; never use absolute venv paths
- **Gitignored files** — verify file existence via `find`/`ls` before concluding a file is absent

## Agents

| Agent | Role |
|-------|------|
| `context-reader` | Read-only; synthesizes `.context/` + codebase into a pre-plan context summary |
| `planner` | Converts context-reader output + task into a concrete, numbered implementation plan |
| `code-reviewer` | Reviews every implementation: format, lint, tests, plan compliance, security |
| `context-updater` | Keeps `.context/` in sync after every significant change |
| `docs-updater` | Updates all human-facing `.md` files after every significant change |
| `log-inspector` | Finds all log files, reads them comprehensively, cross-references source code |
| `pr-comment-addresser` | Validates and applies unresolved PR review comments safely |

## Mandatory workflow

Every task follows a two-phase discipline:

**Before implementation:**
1. `context-reader` → synthesize existing docs and codebase state
2. `planner` → produce a concrete, reviewable plan
3. Resolve any clarifying questions before writing code

**After implementation:**
1. `code-reviewer` → must PASS before proceeding
2. `context-updater` → keep `.context/` current
3. `docs-updater` → keep human-facing docs current

## Usage

1. Copy the `.github/` and `.context/` directories into your project root
2. Customize `.github/copilot-instructions.md` for your project's specific rules
3. Remove or extend individual `.instructions.md` files as needed
4. Run `new-project` prompt in Copilot Chat to scaffold a new project end-to-end

The `.context/` directory becomes the living source of truth for your codebase. Agents read it before planning and update it after implementing.

## Requirements

- VS Code with the [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) extension
- GitHub Copilot subscription with agent mode enabled

## License

MIT — see [LICENSE](LICENSE)
