# Directory Structure

```
.github/
  copilot-instructions.md       Global always-on coding standards and workflow mandates
  agents/
    context-reader.agent.md     Read-only subagent: reads .context/ + codebase before planning
    planner.agent.md            Read-only subagent: takes context-reader output and produces a concrete step-by-step implementation plan
    context-updater.agent.md    Write subagent: updates .context/ after implementation
    docs-updater.agent.md       Write subagent: updates all human-facing .md files after implementation
    log-inspector.agent.md      Finds all log files, reads them, cross-references source code, reports findings
    code-reviewer.agent.md      Reviews implementation: format/lint/test, plan compliance, consistency, security
    pr-comment-addresser.agent.md  Fetches unresolved PR review threads, validates each suggestion, applies safe changes, runs tests
  hooks/
    context-guard.json          PreCompact hook: reminds agent to document before compaction
  prompts/
    new-project.prompt.md             Scaffold a new project: latest versions, git, .context/, .env.example, pre-commit hooks, initial review
    new-adr.prompt.md                 Create a new Architecture Decision Record in .context/adr/
  skills/                       (not yet created) On-demand domain knowledge packages (SKILL.md files)
  instructions/
    gitignored-files.instructions.md  Always-on rule: verify file existence via find/ls before concluding absence
    python-venv.instructions.md       Always-on rule: discover and activate venv before any Python command; ban absolute venv paths
    package-versions.instructions.md  Always-on rule: check latest stable version before installing any package; reject pre-releases
    git-conventions.instructions.md   Always-on rule: Conventional Commits format, branch naming, atomic commits, PR standards
    pre-commit-hooks.instructions.md   Always-on rule: husky+lint-staged (Node) or pre-commit (Python/Go) with secret scanning
    secrets-discipline.instructions.md  Always-on rule: .env.example required, no secrets in code, secret generation, accidental commit response
    logging-standards.instructions.md   Always-on rule: structured JSON logs, log levels, never log PII/secrets, tracing, recommended libraries
    adr-standards.instructions.md       Always-on rule: when/how to write ADRs, file naming, status lifecycle, integration with decisions.md
    testing-standards.instructions.md   Always-on rule: what to test, test types, naming, coverage (80%), mocking discipline, anti-patterns
    api-design.instructions.md          Always-on rule: REST naming, versioning, HTTP semantics, status codes, error shape, pagination
    accessibility.instructions.md       Frontend rule (tsx/jsx/html/vue/svelte): WCAG 2.1 AA, semantic HTML, contrast, keyboard nav, ARIA, forms
    cicd-standards.instructions.md      Always-on rule: required pipeline gates, no local deploys, branch protection, caching, environments
.context/
  README.md                     Explains this system and the rules for using it
  architecture.md               Tech stack, system design, major components
  structure.md                  This file — directory map
  features.md                   Feature inventory
  decisions.md                  Key decisions and rationale (append-only)
  changelog.md                  Chronological change log (newest first)
```
