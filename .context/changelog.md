# Changelog

Newest first.

---

## 2026-04-20 — Planner agent

- Created `planner.agent.md` (subagent-only, read-only): takes task description + context-reader output, searches for exact affected files, produces numbered step-by-step plan with per-step file/function specifics, test requirements section, and risks section; surfaces clarifying questions if needed
- Updated `copilot-instructions.md` mandatory workflow: added Steps 3–5 (invoke planner, review plan, confirm consistency) before implementation; previously jumped from context-reader directly to implement
- Updated `architecture.md`: added `planner` to Active Agents table
- Updated `structure.md`: added `planner.agent.md` entry
- Updated `features.md`: added `planner` to Living Documentation System agent list, added full feature entry, updated agent count 6→7

---

## 2026-04-16 — PR comment addresser agent

- Created `pr-comment-addresser.agent.md` (user-invocable): fetches unresolved PR threads via GitHub tool or `gh` CLI fallback; evaluates each comment as APPLY/SKIP/CLARIFY; validates suggestions against codebase patterns and `.context/decisions.md`; runs tests+lint after changes; reverts any APPLY that introduces failures; never blindly applies suggestions
- Updated `copilot-instructions.md`: added "Pull Request Comments" section mandating use of the agent and the never-blindly-apply rule
- Updated `architecture.md`: added `pr-comment-addresser` to Active Agents table
- Updated `structure.md`: added `pr-comment-addresser.agent.md` entry
- Updated `features.md`: added agent to Living Documentation System list and added full feature entry

---

## 2026-04-11 — Comprehensive review pass

- `architecture.md`: completed Active Instructions table — added 10 missing instruction entries (was showing only 2 of 12)
- `new-project.prompt.md`: fixed Node Step 6 — added version checks for husky/lint-staged, corrected glob pattern (`yaml,yml,scss` added), added `"prepare": "husky"` script, added secretlint secret scanning
- `new-project.prompt.md`: fixed Python Step 6 — added `ruff-format` hook and `detect-secrets` hook to align with `pre-commit-hooks.instructions.md`
- `new-project.prompt.md`: inserted new Step 7 (GitHub Actions CI/CD pipeline + branch protection); renumbered Steps 7→8, 8→9, 9→10
- `code-reviewer.agent.md`: added "Accessibility violations" to Issues — FAIL list in output format
- `features.md`: updated "Copilot Customization Primitives" from "Scaffolded, not yet populated" to reflect actual active state (12 instructions, 2 prompts, 5 agents)
- `features.md`: updated "New Project Scaffold" from 9 steps to 10 steps with CI/CD step
- `structure.md`: corrected `skills/` entry from "(empty)" to "(not yet created)" — directory does not exist on disk

---

## 2026-04-11 — Testing, API, Accessibility, and CI/CD standards

- Created `testing-standards.instructions.md` (always-on): what/how to test, test types, naming convention, 80% coverage threshold, mocking discipline, anti-patterns
- Created `api-design.instructions.md` (always-on): REST naming, versioning from day one, HTTP semantics, status code table, error response shape, pagination, auth header rules
- Created `accessibility.instructions.md` (frontend-scoped tsx/jsx/html/vue/svelte): WCAG 2.1 AA, semantic HTML, contrast ratios, keyboard nav, ARIA rules, form labels, motion, axe-core testing
- Created `cicd-standards.instructions.md` (always-on): 5 ordered pipeline gates, no local deploys, branch protection, secrets management, dependency caching, staging/production environments, rollback requirement
- Updated `code-reviewer.agent.md` Phase 1 with Step 6 (accessibility scan on frontend files): missing alt, missing labels, outline:none → FAIL; div onClick without role, missing aria-label → WARN

---

## 2026-04-11 — Architecture Decision Records

- Created `adr-standards.instructions.md` (always-on, `applyTo: **`): when/how to write ADRs, `.context/adr/` location, 4-digit sequence naming, status lifecycle, template, integration with decisions.md
- Created `new-adr.prompt.md`: 4-step prompt to determine sequence number, write ADR file, and update decisions.md

---

## 2026-04-11 — Structured logging standards

- Created `logging-standards.instructions.md` (always-on, `applyTo: **`): log level table, structured JSON format, context-as-fields pattern, never-log PII/secrets list, masking patterns, recommended libraries per stack, request tracing, log rotation rules

---

## 2026-04-11 — Secrets & environment variable discipline

- Created `secrets-discipline.instructions.md` (always-on, `applyTo: **`): .env.example required for every .env, structure rules, secret generation commands, .gitignore requirements, accidental-commit response, PR review checklist

---

## 2026-04-11 — Pre-commit hooks instruction

- Created `pre-commit-hooks.instructions.md` (always-on, `applyTo: **`): husky+lint-staged for Node, pre-commit for Python/Go, secret scanning for all stacks; pins versions, forbids --no-verify

---

## 2026-04-11 — New project scaffold prompt

- Created `new-project.prompt.md`: 9-step bootstrap sequence covering version verification, git init, .env.example, .context/ scaffold, pre-commit hooks, initial commit, and code-reviewer run

---

## 2026-04-11 — Git & commit conventions

- Created `git-conventions.instructions.md` (always-on, `applyTo: **`): Conventional Commits format, branch naming (`type/description`), atomic commit rules, PR description standards, no direct commits to `main`

---

## 2026-04-11 — Package version enforcement

- Created `package-versions.instructions.md` (always-on, `applyTo: **`): requires registry version lookup, stable-version check, and security audit before installing any package; covers npm, pip, cargo, go, gem, composer
- Updated `code-reviewer.agent.md` Phase 1 with a new Step 5 (dependency versions): flags pre-release pins as FAIL, outdated patch/minor as WARN

---

## 2026-04-11 — Post-implementation review system

- Created `code-reviewer` agent (user-invocable + subagent): 5-phase review — auto-format, lint, type-check, tests (blocking), plan compliance, codebase consistency, doc consistency, security/OWASP
- Updated `copilot-instructions.md` post-implementation workflow: review runs before context-updater and docs-updater; FAIL result blocks docs step
- Updated `.context/` structure, features, architecture, decisions, and changelog

---

## 2026-04-10 — Comprehensive review and gap fixes

- Fixed stale "README.md" references across copilot-instructions.md, docs-updater frontmatter description, context-guard hook, structure.md
- Updated context-guard PreCompact hook to remind about both context-updater and docs-updater
- Updated .context/README.md to mention docs-updater
- Updated .context/features.md: fixed "two subagents" → "three subagents", added docs-updater to Living Documentation System list
- Updated .context/architecture.md: added Active Agents and Active Instructions tables with all deployed components
- Updated .context/decisions.md: added 4 missing decisions (log-inspector invocability, docs-updater subagent-only, instruction-vs-prompt choices for gitignored and venv rules)

---

## 2026-04-10 — Human README maintenance

- Created `docs-updater` agent (subagent-only): keeps `README.md` in sync after every implementation, writes for human developers, uses `.context/` as source of truth
- Updated `copilot-instructions.md` post-implementation mandate to invoke both `context-updater` and `docs-updater`

---

## 2026-04-10 — Python virtual environment handling

- Created `python-venv.instructions.md` (always-on, `applyTo: **`): enforces venv discovery via `find`, activation before any Python command, new-terminal activation as first action, and bans absolute venv path invocations

---

## 2026-04-09 — Log inspection + gitignored file verification

- Created `log-inspector` agent (user-invocable + subagent): finds all log files via `find`, reads them, cross-references with source code, returns structured report
- Created `gitignored-files.instructions.md` (always-on, `applyTo: **`): mandates `find`/`ls` verification before concluding any file doesn't exist
- Updated `.context/` structure, features, and changelog

---

## 2026-04-09 — Initial setup: Living Documentation System

- Created `.context/` directory with 6 documentation files
- Created `context-reader` subagent (read-only: reads `.context/` + codebase before planning)
- Created `context-updater` subagent (updates `.context/` after implementation)
- Created `context-guard` PreCompact hook (safety net before context compaction)
- Updated `copilot-instructions.md` with mandatory read-first, update-after workflow
