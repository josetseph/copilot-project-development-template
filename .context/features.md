# Features

## Living Documentation System

**Status**: Active  
**Location**: `.context/` + `.github/agents/` + `.github/hooks/`

A read-first, review-after, update-after documentation discipline enforced by agents and a PreCompact hook.

- `context-reader` — reads `.context/` and searches the codebase before any plan is made
- `planner` — converts context-reader output + task description into a concrete, numbered implementation plan
- `code-reviewer` — reviews every implementation before docs: format/lint/test, plan compliance, consistency, security
- `context-updater` — updates `.context/` after every significant implementation
- `docs-updater` — updates all human-facing `.md` files after every significant implementation
- `log-inspector` — finds and analyzes all log files before any log-related debugging task
- `pr-comment-addresser` — validates and applies unresolved PR review comments safely
- `context-guard` hook — fires before context compaction, injects a reminder to document first

---

## Planner

**Status**: Active  
**Location**: `.github/agents/planner.agent.md`

Read-only subagent invoked after `context-reader` and before any implementation. Converts context into a concrete, reviewable plan.

- Takes the task description and full `context-reader` output as input
- Searches the codebase for exact files, interfaces, and patterns relevant to the task
- Produces a numbered, sequential plan where every step names a specific file, function, or config change
- Groups steps into phases where the work naturally separates (data layer, API layer, tests, etc.)
- Includes a **Test Requirements** section — what must be tested, in which file, and at what level
- Includes a **Risks** section — uncertainty, potential breakage, unresolved decisions
- Surfaces **Clarifying Questions** at the top if critical information is missing
- Read-only: does not modify files or implement anything

---

## PR Comment Addresser

**Status**: Active  
**Location**: `.github/agents/pr-comment-addresser.agent.md`

User-invocable agent for working through unresolved pull request review comments with validation.

- Fetches unresolved threads via GitHub PR tool (falling back to `gh` CLI)
- Evaluates each comment: **APPLY** (correct and safe), **SKIP** (mistaken/conflicting), or **CLARIFY** (ambiguous)
- Reads full file context and cross-references codebase patterns before deciding
- Checks `.context/decisions.md` and `architecture.md` — a suggestion that contradicts a documented decision is a SKIP
- Applies only APPLY changes; never modifies test files to force tests to pass
- Runs tests and lint after all changes; reverts any APPLY that causes new failures
- Reports all three categories with reasons; never resolves threads (human reviewer's job)

---

## Testing Standards

**Status**: Active  
**Location**: `.github/instructions/testing-standards.instructions.md`

Always-on instruction (`applyTo: **`) governing how tests are written across all projects.

- **What to test**: public functions, API endpoints, every branch, I/O-touching code; not private internals or third-party libraries
- **Test types**: unit (80%+ of suite), integration (real test DB), e2e (happy paths only)
- **Naming**: descriptive — `test_returns_404_when_user_not_found`, not `test_user`
- **Coverage**: 80% minimum on new code; configured in the test runner, not as a one-off flag
- **Mocking**: mock at system boundaries only (HTTP, DB, filesystem, time) — never mock internal logic
- **Anti-patterns forbidden**: `assert True`, `pass` in test body, order-dependent tests, silently caught exceptions
- Tests ship with the feature; failing tests are blockers; tests must be deterministic

---

## API Design Conventions

**Status**: Active  
**Location**: `.github/instructions/api-design.instructions.md`

Always-on instruction (`applyTo: **`) for consistent HTTP API design.

- **Resource naming**: plural nouns (`/users`), no verbs in paths, nested for ownership, kebab-case
- **Versioning**: always version from day one (`/v1/`); never break existing versions
- **HTTP semantics**: correct method per operation; GET never modifies state
- **Status codes**: explicit table (200/201/204/400/401/403/404/409/422/429/500)
- **Error shape**: consistent JSON `{ error: { code, message, details[] } }`; no stack traces to clients
- **Conventions**: camelCase JSON fields, ISO 8601 dates, no nulls in arrays, `[]` not `null` for empty lists
- **Pagination**: required on all list endpoints; cursor-based preferred
- **Auth**: `Authorization: Bearer` header only — never tokens in query params

---

## Accessibility Standards

**Status**: Active  
**Location**: `.github/instructions/accessibility.instructions.md`

Frontend-scoped instruction (`applyTo: **/*.{tsx,jsx,html,vue,svelte}`) — WCAG 2.1 Level AA minimum.

- **Semantic HTML**: correct element for the job (`<button>` not `<div onClick>`); landmark elements; logical heading hierarchy
- **Images**: `alt` required on all `<img>`; empty `alt=""` for decorative; icon-only buttons need `aria-label`
- **Colour contrast**: 4.5:1 for text, 3:1 for large text and UI components; never convey meaning by colour alone
- **Keyboard nav**: all interactive elements keyboard-reachable; visible focus indicator required; no `outline: none` without replacement; modals trap focus
- **ARIA**: native elements first; no redundant roles; `aria-live` for dynamic content; follow APG for complex widgets
- **Forms**: every input has a `<label>`; errors linked via `aria-describedby`; placeholder is not a label
- **Motion**: `prefers-reduced-motion` respected; no auto-playing animations > 5s without pause control
- **Testing**: axe-core automated + keyboard walkthrough + screen reader smoke test before shipping

---

## CI/CD Pipeline Standards

**Status**: Active  
**Location**: `.github/instructions/cicd-standards.instructions.md`

Always-on instruction (`applyTo: **`) governing CI/CD pipeline structure and deployment discipline.

- **5 required gates** (in order, fail-fast): lint → type-check → tests → security scan → build
- **No local deploys**: all deployments via CI pipeline only
- **Branch protection**: `main` requires passing CI + 1 review; no direct pushes or force pushes
- **Secrets**: stored in CI secrets manager; never in workflow files; never printed in logs
- **Caching**: always cache package manager dependencies with lockfile-keyed cache
- **Environments**: staging (auto on merge to `main`), production (manual approval required)
- **Rollback**: every deployment reversible within 5 minutes; migrations must be backward-compatible
- **Notifications**: `main` failures notify whole team; PR failures notify PR author only

---

## Architecture Decision Records (ADRs)

**Status**: Active  
**Location**: `.github/instructions/adr-standards.instructions.md`, `.github/prompts/new-adr.prompt.md`

Always-on instruction + reusable prompt for documenting significant architectural decisions.

- **When to write**: hard-to-reverse decisions, multi-component impact, non-obvious choices, rejected alternatives matter
- **Location**: `.context/adr/XXXX-<kebab-title>.md` (4-digit sequence, immutable once accepted)
- **Status lifecycle**: Proposed → Accepted → Superseded / Deprecated
- **Template**: Context, Options Considered (pros/cons), Decision, Consequences (positive, trade-offs, risks), References
- **Integration**: every ADR also gets a one-line summary in `decisions.md`
- **`new-adr` prompt**: determines next sequence number, writes the file, updates `decisions.md`
- Rule: ADR must be written before or immediately after implementation — not retroactively

---

## Structured Logging Standards

**Status**: Active  
**Location**: `.github/instructions/logging-standards.instructions.md`

Always-on instruction (`applyTo: **`) governing how logs are written across all services.

- **Log levels**: DEBUG/INFO/WARNING/ERROR/CRITICAL with clear usage rules; `INFO` default in prod
- **Structured JSON format** in production; every entry includes timestamp (ISO 8601 UTC), level, message, service, trace_id
- **Context as fields** — never embed variables in message strings
- **Never log sensitive data**: passwords, tokens, card numbers, SSNs, session tokens, PII — truncate/mask if needed
- **Recommended libraries**: structlog (Python), pino (Node), slog/zap (Go), tracing (Rust)
- **Request tracing**: every request gets a correlation ID, attached to all log lines, returned in response header
- **Log rotation & retention**: no unbounded files, 30-day minimum retention, ship to central store
- Prohibits `print()` / `console.log()` for application logging

---

## Secrets & Environment Variable Discipline

**Status**: Active  
**Location**: `.github/instructions/secrets-discipline.instructions.md`

Always-on instruction (`applyTo: **`) governing how secrets and environment variables are managed.

- `.env.example` is **mandatory** alongside any `.env`; committed to git; contains no real secrets; every variable documented with comment
- Clear table of what belongs in `.env` vs. config files vs. constants
- Secure secret generation patterns (`openssl rand`, `crypto.randomUUID`)
- Required `.gitignore` entries (`.env`, `.env.local`, `.env.*.local`, etc.)
- Accidental commit response: rotate immediately, `git filter-repo` to purge history
- PR review checklist: no secrets in diff, new vars in `.env.example`, `.env` gitignored

---

## Pre-Commit Hooks

**Status**: Active  
**Location**: `.github/instructions/pre-commit-hooks.instructions.md`

Always-on instruction (`applyTo: **`) requiring pre-commit hooks on every project before the first feature branch.

- **Node**: husky + lint-staged; runs eslint+prettier on staged files; `prepare` script auto-installs hooks
- **Python**: pre-commit with black, ruff, isort, detect-secrets; all hook `rev` values pinned to verified stable tags
- **Go**: pre-commit with go-fmt, go-vet, go-lint
- **All stacks**: secret scanning required (detect-secrets or secretlint)
- Hooks must pass on initial scaffold (`pre-commit run --all-files`) before first commit
- `git commit --no-verify` is forbidden except in documented emergencies

---

## New Project Scaffold

**Status**: Active  
**Location**: `.github/prompts/new-project.prompt.md`

A reusable prompt that bootstraps a new project in 10 steps, applying all coding standards from the start.

1. Verify latest stable version of framework + scaffolding tool (no pre-releases)
2. Scaffold with verified version
3. Initialize git (`main` branch, stack-appropriate `.gitignore`)
4. Create `.env.example` with placeholder values and comments for every variable
5. Create `.context/` scaffold (all 6 files, pre-filled with initial state)
6. Install and configure pre-commit hooks (husky + lint-staged for Node; pre-commit for Python)
7. Configure GitHub Actions CI/CD pipeline (5 gates in order) and branch protection
8. Make initial commit (`chore: initial project setup`)
9. Run `code-reviewer` on the scaffold
10. Invoke `context-updater` + `docs-updater`

---

## Git & Commit Conventions

**Status**: Active  
**Location**: `.github/instructions/git-conventions.instructions.md`

Always-on instruction (`applyTo: **`) enforcing consistent version control practices across all projects.

- **Conventional Commits** — `<type>(<scope>): <description>`; 11 allowed types (`feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `perf`, `test`, `ci`, `build`, `revert`)
- **Breaking changes** — `!` suffix + `BREAKING CHANGE:` footer
- **Branch naming** — `<type>/<short-kebab-description>` (e.g. `feat/user-auth`, `fix/login-redirect`)
- **Atomic commits** — one logical change per commit; never bundle unrelated changes
- **PR standards** — title follows conventional commit format; description requires summary, linked issues, testing notes
- **No direct commits to `main`** — all changes via branch + PR

---

## Log Inspection

**Status**: Active  
**Location**: `.github/agents/log-inspector.agent.md`

Dedicated agent for finding and analyzing log files before acting on any log-related task.

- Runs `find` across the entire project for all `*.log*` variations
- Reads every log file in full, focusing on errors and recent entries
- Cross-references log messages with the source code that generated them
- Returns a structured report (files found, key findings, source origins, severity, next steps)
- User-invocable (`/log-inspector`) and also available as a subagent

---

## Gitignored File Verification

**Status**: Active  
**Location**: `.github/instructions/gitignored-files.instructions.md`

Always-on instruction (`applyTo: **`) that enforces filesystem-level verification before concluding any file doesn't exist.

- Covers `.env*`, `*.log*`, secrets, config files, temp directories
- Requires `find` or `ls -la` before declaring absence
- Prevents false "file not found" responses for gitignored/hidden files

---

## Package Version Enforcement

**Status**: Active  
**Location**: `.github/instructions/package-versions.instructions.md`

Always-on instruction (`applyTo: **`) that enforces latest stable version checks before any package is installed.

- Look up current latest version via registry query (`npm show`, `pip index versions`, `cargo search`, etc.) before installing
- Reject any version with a pre-release label (`alpha`, `beta`, `rc`, `canary`, `next`, `preview`, `experimental`) — use the latest stable instead
- Run a security audit after install (`npm audit`, `pip-audit`, `cargo audit`)
- Applies to scaffolding tools too (e.g. `create-next-app`) — verify both tool and embedded framework version
- `code-reviewer` Phase 1 includes a dedicated dependency version step that flags outdated or pre-release pins as FAIL or WARN

---

## Copilot Customization Primitives

**Status**: Active  
**Location**: `.github/`

All VS Code Copilot customization primitive types are actively populated. `SKILL.md` is the only type not yet used:

- `.instructions.md` — 12 active files covering testing, API design, accessibility, CI/CD, git conventions, logging, secrets, pre-commit hooks, ADRs, package versions, gitignored-file verification, and Python venv
- `.prompt.md` — 2 active files: `new-project` (10-step scaffold) and `new-adr` (ADR creation)
- `.agent.md` — 7 active agents: `context-reader`, `planner`, `context-updater`, `docs-updater`, `log-inspector`, `code-reviewer`, `pr-comment-addresser`
- `SKILL.md` — not yet created; reserved for on-demand deep domain knowledge packages
