---
applyTo: "**"
---

## Verifying File Existence (gitignored and hidden files)

Many important project files are gitignored or hidden and will **not** appear in workspace file indexes or search results. This includes `.env`, log files, secrets, build outputs, and temporary files.

**Before concluding that any file does not exist, you MUST verify using shell/filesystem tools.**

### Required verification steps

When a file is not found via workspace search, always run at minimum:

```sh
find . -name "<filename>" -not -path "*/.git/*"
```

Or for pattern-based searches (e.g. all .env variants):

```sh
find . -name ".env*" -not -path "*/node_modules/*" -not -path "*/.git/*"
```

You may also use `ls -la <directory>` to inspect directory contents including hidden files.

### Common gitignored files to always verify this way

- `.env`, `.env.local`, `.env.development`, `.env.production`, `.env.*`
- `*.log`, `*.log.*`, `*.log-*`
- `config/secrets.*`, `config/credentials.*`
- `tmp/`, `storage/`, `var/`, `.cache/`
- Any file the user references that is not found via standard search

### Rule

**Never tell the user a file does not exist unless a filesystem-level `find` or `ls` command has confirmed its absence.** Workspace indexing tools are insufficient for this determination.
