---
description: "Bootstrap a new project applying all coding standards from scratch: latest stable scaffold, git setup, .context/ documentation, .env.example, pre-commit hooks, and initial code review."
---

# New Project Setup

You are setting up a brand new project. Follow every step in order. Do not skip steps. This prompt applies the full suite of coding standards from the very beginning.

## Inputs required

Before starting, confirm:

1. **Project name** — used for directory name, repo name, package name
2. **Stack** — e.g. Next.js, Python/FastAPI, Go, Ruby on Rails, etc.
3. **Primary framework** (if applicable) — e.g. React, Express, Django
4. **Description** — one sentence describing what the project does

---

## Step 1 — Verify latest stable versions

Before scaffolding anything, look up the current latest stable version of the primary framework and its scaffolding tool:

- **Next.js / React**: `npm show create-next-app version` and `npm show next version`
- **Python frameworks** (FastAPI, Django, Flask): `pip index versions <package> 2>&1 | head -3`
- **Go**: check pkg.go.dev for the module's latest stable tag
- **Rust**: `cargo search <crate> --limit 1`
- **Other**: use the appropriate registry query from `package-versions.instructions.md`

Reject any pre-release version (`alpha`, `beta`, `rc`, `canary`, `next`, `preview`). Use the highest stable version.

Record the verified version before proceeding.

---

## Step 2 — Scaffold the project

Run the scaffolding command using the verified stable version. Example patterns:

```sh
# Next.js
npx create-next-app@<verified-version> <project-name> --typescript --eslint --tailwind --app

# Python (create directory + venv)
mkdir <project-name> && cd <project-name>
python3 -m venv venv
source venv/bin/activate
pip install <framework>==<verified-version>

# Go
mkdir <project-name> && cd <project-name>
go mod init github.com/<org>/<project-name>
```

Use `--typescript` for all JavaScript projects unless the user explicitly requests plain JS.

---

## Step 3 — Initialize git

```sh
cd <project-name>
git init
git checkout -b main
```

Create a `.gitignore` appropriate for the stack. At minimum include:

- **Node**: `node_modules/`, `.next/`, `dist/`, `.env`, `.env.local`, `*.log`
- **Python**: `venv/`, `__pycache__/`, `*.pyc`, `.env`, `*.log`, `dist/`, `build/`, `*.egg-info/`
- **Go**: `bin/`, `*.exe`, `.env`
- **All**: `.DS_Store`, `*.log`, `*.log.*`

---

## Step 4 — Create `.env.example`

Create a `.env.example` file at the project root. This file:

- **Is committed to source control** — it documents required environment variables
- **Contains no real secrets** — use placeholder values only
- **Documents every variable** — add a comment for each one explaining what it is and where to get it

Template:

```sh
# Application
APP_ENV=development          # development | staging | production
APP_PORT=3000                # Port the server listens on
APP_SECRET_KEY=              # Generate with: openssl rand -hex 32

# Database
DATABASE_URL=                # e.g. postgresql://user:pass@localhost:5432/dbname

# External services (add as needed)
# STRIPE_SECRET_KEY=         # Stripe dashboard → Developers → API keys
# SENDGRID_API_KEY=          # SendGrid dashboard → Settings → API keys
```

Add any framework-specific variables discovered during scaffolding.

---

## Step 5 — Initialize `.context/`

Create the `.context/` documentation directory with all six scaffold files:

### `.context/README.md`

```markdown
# Context Directory

This directory is the **source of truth** for this codebase's current state.

It is maintained by automated agents (`context-updater`, `docs-updater`) after every significant change.
Do not edit manually except to bootstrap — let the agents keep it current.

## Files

- `architecture.md` — tech stack, system design, major components
- `structure.md` — directory map and file purposes
- `features.md` — feature inventory
- `decisions.md` — key decisions and rationale (append-only)
- `changelog.md` — chronological change log (newest first)
```

### `.context/architecture.md`

```markdown
# Architecture

## Stack

| Layer     | Technology            |
| --------- | --------------------- |
| Language  | <language + version>  |
| Framework | <framework + version> |
| Database  | <database, if any>    |
| Hosting   | <not yet determined>  |

## System Design

_To be documented as the project evolves._

## Active Agents

| Agent                   | Role                                                    |
| ----------------------- | ------------------------------------------------------- |
| `context-reader`        | Read-only; synthesizes .context/ before planning        |
| `planner`               | Read-only; converts context + task into a concrete plan |
| `context-updater`       | Updates .context/ after every implementation            |
| `docs-updater`          | Updates human-facing .md files after every change       |
| `log-inspector`         | Finds and analyzes log files before debugging tasks     |
| `code-reviewer`         | Reviews implementation before documentation             |
| `pr-comment-addresser`  | Validates and applies unresolved PR review comments     |
```

### `.context/structure.md`

```markdown
# Directory Structure

_To be filled in as the project grows. Update via context-updater after each significant change._

\`\`\`
<project-name>/
.env.example Required environment variables (no real secrets)
.gitignore  
 .context/ Living documentation (managed by agents)
\`\`\`
```

### `.context/features.md`

```markdown
# Features

_No features implemented yet. Updated automatically by context-updater._
```

### `.context/decisions.md`

```markdown
# Decisions

Append-only. Never delete or edit past entries.

---

## <today's date> — Initial project setup

**Decision**: Use <framework> at version <verified-version>.  
**Rationale**: Latest stable version as of project creation. Verified via registry before scaffolding.
```

### `.context/changelog.md`

```markdown
# Changelog

Newest first.

---

## <today's date> — Project initialized

- Scaffolded with <framework> v<version>
- Git initialized with `main` as default branch
- `.env.example` created
- `.context/` documentation scaffold created
- Pre-commit hooks configured
```

---

## Step 6 — Install and configure pre-commit hooks

### Node projects

First, check the latest stable versions:

```sh
npm show husky version
npm show lint-staged version
```

Then install and configure:

```sh
npm install --save-dev husky lint-staged
npx husky init
```

Add to `package.json`:

```json
"scripts": {
  "prepare": "husky"
},
"lint-staged": {
  "*.{js,ts,jsx,tsx}": ["eslint --fix", "prettier --write"],
  "*.{json,md,yaml,yml,css,scss}": ["prettier --write"]
}
```

Update `.husky/pre-commit`:

```sh
npx lint-staged
```

Add secret scanning — check the latest stable version first, then install:

```sh
npm show secretlint version
npm show @secretlint/secretlint-rule-preset-recommend version
npm install --save-dev secretlint @secretlint/secretlint-rule-preset-recommend
```

Add to `lint-staged` in `package.json`:

```json
"*.{js,ts,json,yaml,yml,env*}": ["secretlint"]
```

### Python projects

```sh
pip install pre-commit
```

Create `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: <latest-stable-tag>
    hooks:
      - id: black
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: <latest-stable-tag>
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/PyCQA/isort
    rev: <latest-stable-tag>
    hooks:
      - id: isort
  - repo: https://github.com/Yelp/detect-secrets
    rev: <latest-stable-tag>
    hooks:
      - id: detect-secrets
        args: [--baseline, .secrets.baseline]
```

Then run:

```sh
pre-commit install
```

Look up the latest stable tag for each hook repo before adding it — do not hardcode versions without verifying.

---

## Step 7 — Configure CI/CD pipeline

Create `.github/workflows/ci.yml` with the 5 required gates in order. Adapt commands and cache paths for the project's stack — see `cicd-standards.instructions.md` for stack-specific details.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Cache dependencies
        uses: actions/cache@v4
        with:
          path: ~/.npm # adjust per cicd-standards.instructions.md
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npm run typecheck

      - name: Test
        run: npm test -- --coverage

      - name: Security audit
        run: npm audit --audit-level=high

      - name: Build
        run: npm run build
```

After pushing this file, configure branch protection in the repository settings (Settings → Branches → Add rule for `main`):

- Require status checks to pass before merging (select the CI job)
- Require at least 1 approving review
- Do not allow bypassing the above settings

---

## Step 8 — Initial commit

```sh
git add .
git commit -m "chore: initial project setup"
```

This initial commit is the one exception where a branch PR is not required — the `main` branch must have an initial commit before branching is possible.

---

## Step 9 — Run code-reviewer

Invoke the `code-reviewer` subagent with:

- **Implementation summary**: "Initial project scaffold for <project-name> using <framework> v<version>"
- **Plan**: the steps above

Review output:

- If **FAIL**: address issues before proceeding
- If **PASS** or **PASS WITH WARNINGS**: continue

---

## Step 10 — Invoke context-updater and docs-updater

```
Invoke context-updater: "Initial project scaffold complete. Stack: <framework> v<version>. Git initialized. .env.example created. Pre-commit hooks configured."
Invoke docs-updater: same summary
```

---

## Done

The project is now ready for feature development. All future work follows the standard workflow:

1. `context-reader` before planning
2. `planner` to produce the implementation plan
3. Implement
4. `code-reviewer` after implementation
5. `context-updater` + `docs-updater` to close the loop
