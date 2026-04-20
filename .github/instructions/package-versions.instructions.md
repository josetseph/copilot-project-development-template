---
applyTo: "**"
---

## Package Version Rules

Never install, scaffold, or pin a package to a hardcoded version without first verifying the latest stable release. This applies to all package managers (npm/yarn/pnpm, pip, cargo, go, gem, composer) and to all scaffolding tools that embed version numbers (create-next-app, create-react-app, etc.).

### Required steps before installing any package

1. **Fetch the latest version** using the package manager's registry query:

   | Ecosystem  | Command to get latest version                       |
   | ---------- | --------------------------------------------------- |
   | npm / yarn | `npm show <package> version`                        |
   | pip        | `pip index versions <package> 2>&1 \| head -5`      |
   | cargo      | `cargo search <crate> --limit 1`                    |
   | go         | `go list -m -versions <module>` or check pkg.go.dev |
   | gem        | `gem search -r <gem> --exact`                       |
   | composer   | `composer show <vendor/package> --available`        |

2. **Verify it is stable** — reject any version that contains a pre-release label:
   - Reject: `alpha`, `beta`, `rc`, `dev`, `canary`, `next`, `preview`, `experimental`, `nightly`
   - Accept: a plain semver like `14.2.3` or `2.0.0`
   - If the latest tagged release is a pre-release, use the most recent stable version instead (look for the `latest` dist-tag on npm, or the highest non-pre-release version on other registries)

3. **Check for known security vulnerabilities** in that version before pinning:
   - **npm**: run `npm audit` after installing; if critical or high vulnerabilities affect the package, choose the patched version or a safe alternative
   - **pip**: run `pip-audit` (install with `pip install pip-audit`) if available; otherwise check [PyPI Advisories](https://pypi.org/security/)
   - **cargo**: `cargo audit` (install `cargo-audit` if not present)
   - **Go**: `govulncheck ./...` if installed; otherwise check the Go Vulnerability Database

### Scaffolding tools

When bootstrapping a project with a scaffolding tool (e.g. `create-next-app`, `vite`, `rails new`, `django-admin startproject`), check the scaffolding tool's own latest stable version first, then verify the framework version it will embed:

```sh
# Example: check create-next-app and the next.js version it will install
npm show create-next-app version
npm show next version
```

Pin the scaffolded project to the stable version you verified, not whatever default the template ships with.

### Rule

**Never assume a version is current.** Always run the registry query first, confirm stability, then install. Do not skip this step even for "minor" dependencies.
