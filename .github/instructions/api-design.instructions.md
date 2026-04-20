---
applyTo: "**"
---

## API Design Conventions

These rules apply to every HTTP API — REST or otherwise. Consistent APIs are predictable, easy to integrate with, and safe to evolve.

### Resource naming

- Use **plural nouns** for collections: `/users`, `/orders`, `/products`
- Use **singular noun + ID** for a specific resource: `/users/{id}`, `/orders/{id}`
- **No verbs in paths** — the HTTP method provides the action:

```
# WRONG
POST /createUser
GET  /getOrder?id=123
POST /users/activate

# CORRECT
POST /users
GET  /orders/123
POST /users/{id}/activations
```

- Use **nested paths for ownership** — when a resource belongs to another:
  - `/users/{id}/orders` — orders belonging to a user
  - `/orders/{id}/items` — items within an order
  - Do not nest more than 2 levels deep

- Use **kebab-case** for multi-word path segments: `/shipping-addresses`, not `/shippingAddresses`

### Versioning

Always version APIs from day one. Never ship an unversioned API.

```
/v1/users
/v1/orders/{id}
```

Rules:

- Version prefix goes at the root of the path: `/v1/...`
- **Never break an existing version** — add `/v2/` for breaking changes; keep `/v1/` alive for a deprecation window
- Deprecation must be communicated via a `Deprecation` response header and documented timeline

### HTTP method semantics

| Method | Safe | Idempotent | Use for                             |
| ------ | ---- | ---------- | ----------------------------------- |
| GET    | Yes  | Yes        | Read a resource or collection       |
| POST   | No   | No         | Create a resource or trigger action |
| PUT    | No   | Yes        | Full replacement of a resource      |
| PATCH  | No   | No         | Partial update of a resource        |
| DELETE | No   | Yes        | Remove a resource                   |

- GET requests must **never** modify state
- PUT requires the full resource body — use PATCH for partial updates
- DELETE returns `204 No Content` on success, not `200 OK`

### Status codes

Use the correct status code — do not default to `200` for everything.

| Code | When to use                                                         |
| ---- | ------------------------------------------------------------------- |
| 200  | Successful GET, PUT, PATCH                                          |
| 201  | Successful POST that created a resource; include `Location` header  |
| 204  | Successful DELETE or action with no response body                   |
| 400  | Malformed request — bad syntax, missing required field              |
| 401  | Not authenticated — missing or invalid credentials                  |
| 403  | Authenticated but not authorized — valid token, insufficient access |
| 404  | Resource not found                                                  |
| 409  | Conflict — resource already exists, state machine violation         |
| 422  | Validation error — well-formed request that fails business rules    |
| 429  | Rate limit exceeded                                                 |
| 500  | Unexpected server error — never expose stack traces to clients      |

### Error response shape

All error responses must use this exact JSON structure:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "must be a valid email address"
      }
    ]
  }
}
```

Rules:

- `code` is a machine-readable snake_case string — stable across API versions
- `message` is a human-readable string — may change; clients must not parse it
- `details` is optional — include for validation errors with field-level specifics
- Never expose stack traces, internal error messages, or database errors to clients

### Request and response conventions

**JSON field naming**: use `camelCase` for all JSON keys:

```json
{ "firstName": "John", "createdAt": "2026-04-11T00:00:00Z" }
```

**Dates and timestamps**: ISO 8601 UTC always — `2026-04-11T14:32:00.000Z`

**Booleans**: never use `0`/`1` or `"true"`/`"false"` strings — use JSON `true`/`false`

**Nulls in arrays**: never return `null` inside an array — filter them out or return an empty array

**Empty collections**: return `[]`, never `null`, for empty lists

### Pagination

Never return unbounded collections. All list endpoints must be paginated.

Prefer **cursor-based pagination** for large or frequently-updated datasets:

```json
{
  "data": [...],
  "pagination": {
    "nextCursor": "eyJpZCI6MTAwfQ==",
    "hasMore": true
  }
}
```

Use **offset pagination** only for small, static datasets where random access is needed:

```json
{
  "data": [...],
  "pagination": {
    "total": 42,
    "page": 2,
    "perPage": 10
  }
}
```

Default page size must be documented. Maximum page size must be enforced server-side.

### Authentication

- Use `Authorization: Bearer <token>` header — never put tokens in query parameters
- Query parameter tokens appear in server logs, browser history, and referrer headers
- Tokens in headers are not logged by default

### Rules

- **Version from day one** — an unversioned API is a versioned API you can never change
- **Never return 200 for errors** — use the correct status code
- **Error responses must always be JSON** — never return plain text errors from an API
- **Never expose internals** — no stack traces, no DB error messages, no internal IDs that reveal implementation
- **GET requests must be safe** — a GET that modifies state is a bug
