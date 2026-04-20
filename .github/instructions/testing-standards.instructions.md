---
applyTo: "**"
---

## Testing Standards

Tests are not optional. Every feature, bug fix, and non-trivial change must include tests. These rules govern what to test, how to name and organize tests, and what patterns to avoid.

### What must be tested

- Every public function or method — including edge cases and error paths
- Every API endpoint — success response, validation errors, auth failure, not-found
- Every branching condition — both sides of every `if`
- Any code that touches I/O — database, filesystem, network, external APIs

Do **not** test:

- Private/internal implementation details — test behavior, not structure
- Third-party library internals — trust them; test your integration with them
- Generated code or framework boilerplate

### Test types and when to use each

| Type        | Scope                          | Speed  | Use for                                                    |
| ----------- | ------------------------------ | ------ | ---------------------------------------------------------- |
| Unit        | Single function/class          | Fast   | Business logic, transformations, utilities                 |
| Integration | Multiple components + real I/O | Medium | DB queries, service interactions, API handlers             |
| End-to-end  | Full system via public API/UI  | Slow   | Critical user journeys — do not use for exhaustive testing |

Rules:

- Unit tests are the majority — aim for 80%+ of the test suite
- Integration tests use a real test database, not mocks of the DB layer
- E2e tests cover happy paths only — not every error case

### Test file naming and location

| Stack   | Convention                                                            |
| ------- | --------------------------------------------------------------------- |
| Python  | `tests/test_<module>.py` or `<module>/test_<file>.py`                 |
| JS / TS | `<module>.test.ts` or `<module>.spec.ts` colocated next to source     |
| Go      | `<file>_test.go` in the same package                                  |
| Rust    | `#[cfg(test)]` module in the same file; integration tests in `tests/` |
| Ruby    | `spec/<module>_spec.rb`                                               |

### Naming tests

Test names must describe **what the code does under what condition** — not what the function is called.

```python
# WRONG
def test_user():
def test_create():

# CORRECT
def test_returns_404_when_user_not_found():
def test_raises_validation_error_when_email_is_missing():
def test_sends_welcome_email_after_successful_registration():
```

```ts
// WRONG
it("works");
it("handles error");

// CORRECT
it("returns 401 when token is expired");
it("creates order and decrements inventory atomically");
```

### Coverage

- Minimum **80% line coverage** on all new code
- Coverage is a floor, not a goal — 80% with meaningful tests beats 100% with trivial ones
- Never write tests solely to hit a coverage number — test meaningful behavior
- Configure coverage in the test runner, not as a one-off flag:
  - Python: `[tool.pytest.ini_options] addopts = "--cov --cov-fail-under=80"` in `pyproject.toml`
  - JS/TS: `coverageThreshold` in `jest.config.ts` or `vitest.config.ts`
  - Go: `go test -cover ./...` (no built-in threshold; enforce in CI)

### Mocking discipline

Mock at **system boundaries only** — not at internal function calls.

```python
# CORRECT — mock the HTTP client, not your own service
with mock.patch("httpx.AsyncClient.get") as mock_get:
    ...

# WRONG — mocking your own internal function
with mock.patch("myapp.services.user_service.calculate_score") as mock_calc:
    ...
```

What to mock:

- External HTTP calls
- Database (unit tests only — integration tests use a real test DB)
- Filesystem operations
- Time (`datetime.now()`, `Date.now()`)
- Random number generators

What **not** to mock:

- Internal service or domain logic
- Data transformations and pure functions
- Anything you own and could test directly

### Per-stack test runners

| Stack  | Runner         | Command                                         |
| ------ | -------------- | ----------------------------------------------- |
| Python | pytest         | `pytest --tb=short` (add `--cov` if configured) |
| JS/TS  | Jest or Vitest | `npm test` or `npx vitest`                      |
| Go     | built-in       | `go test ./...`                                 |
| Rust   | built-in       | `cargo test`                                    |
| Ruby   | RSpec          | `bundle exec rspec`                             |

### Anti-patterns — never do these

```python
# Empty test — always passes, tests nothing
def test_something():
    assert True

# Test that depends on another test's side effects
def test_b():
    assert db.count() == 2  # relies on test_a having run first

# Testing private internals
def test_internal_helper():
    assert user._hash_password("secret") == "..."
```

- Never use `pass` in a test body
- Never write tests that must run in a specific order — each test must be fully independent
- Never assert on exact log output — it couples tests to implementation details
- Never catch exceptions silently in tests — let them propagate

### Rules

- **Tests ship with the feature** — never merge a feature without its tests
- **A failing test is a blocker** — do not disable, skip, or delete a test to make CI pass; fix the code
- **Tests must be deterministic** — a test that passes sometimes and fails other times is a bug, not noise
- **No test database shared between developers** — each developer runs tests against their own isolated instance
