---
applyTo: "**"
---

## Pre-Commit Hooks

Every project must have pre-commit hooks configured before the first feature branch is opened. Hooks run locally and catch formatting, lint, and secret-leakage issues before they ever reach a remote branch.

### Node / JavaScript / TypeScript projects

Use **husky** + **lint-staged**:

```sh
# Check latest stable versions first
npm show husky version
npm show lint-staged version

npm install --save-dev husky lint-staged
npx husky init
```

Add `lint-staged` configuration to `package.json`:

```json
"lint-staged": {
  "*.{js,ts,jsx,tsx}": ["eslint --fix", "prettier --write"],
  "*.{json,md,yaml,yml,css,scss}": ["prettier --write"]
}
```

Update `.husky/pre-commit` to run lint-staged:

```sh
npx lint-staged
```

Add a `prepare` script so hooks install automatically after `npm install`:

```json
"scripts": {
  "prepare": "husky"
}
```

### Python projects

Use **pre-commit**:

```sh
pip install pre-commit
```

Create `.pre-commit-config.yaml` at the project root. Always verify the latest stable `rev` for each hook repo before writing the file:

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: <latest-stable-tag> # verify: pip index versions black | head -3
    hooks:
      - id: black

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: <latest-stable-tag> # verify: pip index versions ruff | head -3
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/PyCQA/isort
    rev: <latest-stable-tag> # verify: pip index versions isort | head -3
    hooks:
      - id: isort

  - repo: https://github.com/Yelp/detect-secrets
    rev: <latest-stable-tag> # verify: pip index versions detect-secrets | head -3
    hooks:
      - id: detect-secrets
        args: [--baseline, .secrets.baseline]
```

Then install the hooks:

```sh
pre-commit install
pre-commit run --all-files   # verify everything passes on existing code
```

### Go projects

Use **pre-commit** with Go-specific hooks:

```yaml
repos:
  - repo: https://github.com/dnephin/pre-commit-golang
    rev: <latest-stable-tag>
    hooks:
      - id: go-fmt
      - id: go-vet
      - id: go-lint
```

### All projects — secret scanning

Regardless of stack, always add a secret-scanning hook. For Node projects, add **detect-secrets** via pre-commit or use **secretlint**:

```sh
# Node alternative
npm install --save-dev secretlint @secretlint/secretlint-rule-preset-recommend
```

Add to `lint-staged`:

```json
"*.{js,ts,json,yaml,yml,env*}": ["secretlint"]
```

### Rules

- **Never skip hooks** — do not use `git commit --no-verify` except in documented emergencies (and revert the bypass on the next commit)
- **Hooks must be fast** — if a hook takes more than ~5 seconds, it belongs in CI, not pre-commit
- **All hooks must pass on the initial scaffold** — run `pre-commit run --all-files` (Python) or `npx lint-staged` on all files to confirm before the first real commit
- **Pin hook versions** — never use `latest` or floating tags; verify and pin to exact stable versions
