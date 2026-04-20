---
applyTo: "**"
---

## Secrets & Environment Variable Discipline

Secrets must never appear in source code. Every project that uses environment variables must follow these rules.

### The `.env.example` rule

Every project with a `.env` file **must** also have a `.env.example` file:

| File           | Committed to git? | Contains real secrets? | Purpose                          |
| -------------- | ----------------- | ---------------------- | -------------------------------- |
| `.env`         | NO — gitignored   | YES                    | Local runtime secrets            |
| `.env.example` | **YES**           | NO                     | Documents all required variables |

`.env.example` is the contract between the codebase and anyone who sets it up. It must be kept in sync with `.env` at all times — if you add a variable to `.env`, you must add the corresponding documented placeholder to `.env.example` in the same commit.

### `.env.example` structure

Every variable must have an inline comment explaining what it is and how to obtain it:

```sh
# ── Application ────────────────────────────────────────────────────
APP_ENV=development           # development | staging | production
APP_PORT=3000                 # Port the server listens on
APP_SECRET_KEY=               # Generate: openssl rand -hex 32

# ── Database ───────────────────────────────────────────────────────
DATABASE_URL=                 # postgresql://user:pass@localhost:5432/dbname

# ── External Services ──────────────────────────────────────────────
# STRIPE_SECRET_KEY=          # Stripe dashboard → Developers → API keys
# SENDGRID_API_KEY=           # SendGrid dashboard → Settings → API keys
```

Rules for `.env.example` content:

- Use **empty values** for secrets (`SECRET_KEY=`) — never a real value, even a fake-looking one
- Use **example values** for non-secret config (`APP_PORT=3000`, `APP_ENV=development`)
- Comment out optional variables with `#`
- Group related variables with section headers

### What belongs in `.env` vs. elsewhere

| Type                                 | Where it goes                          |
| ------------------------------------ | -------------------------------------- |
| API keys, tokens, passwords          | `.env` only                            |
| Database URLs with credentials       | `.env` only                            |
| Environment name (`APP_ENV`)         | `.env`                                 |
| Non-secret config (timeouts, limits) | config files or constants in code      |
| Per-environment feature flags        | `.env` + documented in `.env.example`  |
| Encryption keys, signing secrets     | `.env` only, generated per environment |

### Generating secrets

Always generate cryptographically secure secrets. Never use guessable or short values:

```sh
# 32-byte hex secret (database encryption, CSRF tokens)
openssl rand -hex 32

# 64-byte base64 secret (JWT signing, session keys)
openssl rand -base64 64

# UUID (API keys, webhook secrets)
python3 -c "import uuid; print(uuid.uuid4())"
# or: node -e "console.log(require('crypto').randomUUID())"
```

Never use:

- `password`, `secret`, `changeme`, `dev`, `1234` or any dictionary word
- The same secret across development, staging, and production
- A secret committed anywhere in git history, even temporarily

### `.gitignore` requirements

Every project's `.gitignore` must include:

```
.env
.env.local
.env.*.local
.env.development
.env.staging
.env.production
```

### If a secret is accidentally committed

1. Immediately rotate the secret in every service that uses it — assume it is compromised
2. Remove it from the branch and force-push (after team coordination)
3. Use `git filter-repo` to purge it from history — `git rebase` is insufficient
4. Audit access logs for the affected service for unauthorized use

### Code review checklist

Before approving any PR, verify:

- [ ] No secrets, API keys, or tokens appear in any changed file
- [ ] Any new environment variable is documented in `.env.example`
- [ ] `.env` is in `.gitignore`
- [ ] No hardcoded URLs that embed credentials (e.g. `postgresql://user:pass@...` in source)

### Rule

**If a secret is needed, it goes in `.env`. If a variable is added to `.env`, its placeholder goes in `.env.example` in the same commit. No exceptions.**
