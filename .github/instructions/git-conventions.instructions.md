---
applyTo: "**"
---

## Git & Commit Conventions

These rules apply to every commit, branch, and pull request in every project.

### Commit Message Format

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

- **Subject line**: imperative mood ("add feature" not "added feature"), max 72 characters, no trailing period
- **Body**: add after a blank line when context or rationale is useful; wrap at 72 characters
- **Footer**: reference issues (`Closes #123`) or add `BREAKING CHANGE:` notes

#### Allowed types

| Type       | When to use                                             |
| ---------- | ------------------------------------------------------- |
| `feat`     | A new feature                                           |
| `fix`      | A bug fix                                               |
| `chore`    | Maintenance tasks — dependency updates, config, tooling |
| `docs`     | Documentation only                                      |
| `style`    | Formatting, whitespace — no logic change                |
| `refactor` | Code restructure — no feature addition or bug fix       |
| `perf`     | Performance improvement                                 |
| `test`     | Adding or fixing tests                                  |
| `ci`       | CI/CD pipeline changes                                  |
| `build`    | Build system or external dependency changes             |
| `revert`   | Revert a previous commit                                |

#### Breaking changes

Append `!` after the type/scope and add a `BREAKING CHANGE:` footer:

```
feat(api)!: remove legacy /v1 endpoints

BREAKING CHANGE: /v1/users and /v1/posts have been removed. Use /v2 equivalents.
```

#### Examples

```
feat(auth): add JWT refresh token rotation
fix(checkout): prevent double-submit on slow connections
chore: update dependencies to latest stable
docs(readme): add local setup instructions
refactor(payments): extract Stripe client into service layer
```

---

### Branch Naming

Format: `<type>/<short-kebab-description>`

- Use the same type vocabulary as commits
- Keep descriptions short (3–5 words max)
- Use hyphens, lowercase only — no underscores or uppercase

```
feat/user-auth
fix/login-redirect
chore/update-deps
refactor/payment-service
docs/api-reference
```

Main branches: `main` (production), `develop` (integration if used). Never commit directly to `main`.

---

### Atomic Commits

Each commit must represent **one logical change**. Do not bundle:

- A feature and its tests in separate commits — keep them together
- Two unrelated bug fixes in one commit — split them
- Refactoring mixed with feature additions — separate the refactor first

If you find yourself writing "and" in a commit message subject, split the commit.

---

### Pull Requests

**Title**: follow the same Conventional Commits format as the primary commit message.

```
feat(auth): add JWT refresh token rotation
```

**Description must include**:

1. **Summary** — what was changed and why (1–3 sentences)
2. **Linked issues** — `Closes #N` or `Relates to #N`
3. **Testing notes** — what was tested, how to verify, any edge cases covered
4. **Breaking changes** — if any, call them out explicitly at the top

**Keep PRs small** — a PR that can be reviewed in under 30 minutes is a good PR. Split large features into stacked PRs if needed.

---

### Rule

**Never commit directly to `main`.** All changes go through a branch and a pull request, regardless of how small.
