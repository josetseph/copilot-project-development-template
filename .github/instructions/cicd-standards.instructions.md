---
applyTo: "**"
---

## CI/CD Pipeline Standards

Every project must have a CI/CD pipeline configured before any feature work begins. Pipelines enforce quality gates consistently, eliminate "works on my machine" problems, and make deployments safe and repeatable.

### Required pipeline gates

Every pipeline must run these gates **in order**. Each must pass before the next runs.

| Order | Gate          | What it runs                                           |
| ----- | ------------- | ------------------------------------------------------ |
| 1     | Lint          | `eslint`, `ruff`, `go vet`, `rubocop`, etc.            |
| 2     | Type check    | `tsc --noEmit`, `mypy`, etc. (skip if no static types) |
| 3     | Tests         | Full test suite with coverage threshold enforced       |
| 4     | Security scan | `npm audit`, `pip-audit`, `cargo audit`, or equivalent |
| 5     | Build         | Compile / bundle the artifact                          |

**Fail fast** — if lint fails, do not run tests. A broken pipeline should be obvious immediately, not after 10 minutes.

### No deploys from local

All deployments happen through the CI/CD pipeline. Never run a deploy command from a local machine.

- No `git push` to a deploy-tracking branch from local
- No manual `heroku release`, `aws deploy`, `kubectl apply` from a developer workstation
- Production deployments require a passing pipeline **and** a manual approval gate

### Branch protection rules

`main` must be protected with:

- CI pipeline must pass (all 5 gates)
- At least 1 approving review on pull requests
- No direct pushes — all changes via PR
- No force pushes

### Secrets in CI

Never hardcode secrets in pipeline configuration files.

```yaml
# WRONG — secret visible in source
env:
  API_KEY: "sk_live_abc123"

# CORRECT — secret injected from the secrets store
env:
  API_KEY: ${{ secrets.API_KEY }}
```

Rules:

- Store all secrets in the CI platform's secrets manager (GitHub Actions Secrets, GitLab CI Variables, etc.)
- Never log secrets — audit pipeline logs after first run to confirm nothing sensitive is printed
- Rotate secrets immediately if they appear in pipeline logs

### GitHub Actions structure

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

      # Restore dependency cache before installing
      - name: Cache dependencies
        uses: actions/cache@v4
        with:
          path: ~/.npm # adjust per stack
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

Adjust `runs-on`, cache paths, and commands for the project's stack.

### Caching

Always cache package manager dependencies. Uncached pipelines are slow and waste CI minutes.

| Stack  | Cache path(s)                  | Cache key input                            |
| ------ | ------------------------------ | ------------------------------------------ |
| Node   | `~/.npm` or `node_modules`     | `package-lock.json` hash                   |
| Python | `~/.cache/pip` or `.venv`      | `requirements.txt` / `pyproject.toml` hash |
| Go     | `~/go/pkg/mod`                 | `go.sum` hash                              |
| Rust   | `~/.cargo/registry`, `target/` | `Cargo.lock` hash                          |
| Ruby   | `vendor/bundle`                | `Gemfile.lock` hash                        |

Invalidate the cache when the lockfile changes. Never use a static cache key.

### Deployment environments

| Environment  | Trigger                      | Approval required |
| ------------ | ---------------------------- | ----------------- |
| `staging`    | Auto on merge to `main`      | No                |
| `production` | Manual trigger after staging | Yes — at least 1  |

- `staging` must mirror `production` infrastructure as closely as possible
- Never deploy to `production` without first deploying to `staging` and verifying

### Rollback

Every deployment must be reversible within 5 minutes. Before deploying, confirm:

1. The previous artifact is retained and can be redeployed immediately
2. Database migrations are backward-compatible (the old version of the app can run against the new schema)
3. There is a documented rollback runbook — not a plan to write one later

### Notifications

| Event                          | Who gets notified              |
| ------------------------------ | ------------------------------ |
| Pipeline fails on `main`       | Entire team (Slack, email)     |
| Pipeline fails on a PR branch  | PR author only                 |
| Production deployment succeeds | Entire team                    |
| Production deployment fails    | Entire team — page if critical |

### Rules

- **No deploys from local** — pipelines are the only deployment mechanism
- **Fail fast** — each gate blocks the next; do not run tests if lint fails
- **Secrets go in the secrets store** — never in workflow files, never in logs
- **Cache dependencies** — never run a pipeline without a cache layer for package installs
- **Every merge to `main` auto-deploys to staging** — staging is always current
- **Production requires manual approval** — no automatic production deploys
