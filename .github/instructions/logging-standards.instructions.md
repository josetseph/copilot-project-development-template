---
applyTo: "**"
---

## Structured Logging Standards

Logs are the primary observability tool for running systems. These rules govern how to write logs so they are useful, safe, and consistent across every service.

### Log levels

Use log levels correctly and consistently. Never use `print()`, `console.log()`, or equivalent for application logging in production code — use the structured logger.

| Level      | When to use                                                                  |
| ---------- | ---------------------------------------------------------------------------- |
| `DEBUG`    | Detailed diagnostic info — only useful during development. Never on in prod  |
| `INFO`     | Normal operational events — request received, job started, user logged in    |
| `WARNING`  | Unexpected but recoverable — deprecated usage, retried operation, slow query |
| `ERROR`    | A failure that affects a specific operation, but the service keeps running   |
| `CRITICAL` | Service-level failure — the application cannot continue operating            |

Rules:

- Default production log level: `INFO`
- Default development log level: `DEBUG`
- Never log at `DEBUG` in a hot path — it creates noise and performance overhead
- `ERROR` and above must always include the exception/stack trace

### Structured format

Always log in **structured JSON** format in production. Human-readable text is acceptable in development only.

Every log entry must include:

```json
{
  "timestamp": "2026-04-11T14:32:00.000Z", // ISO 8601 UTC
  "level": "error",
  "message": "Payment processing failed",
  "service": "checkout-api",
  "trace_id": "abc123", // request/correlation ID
  "error": {
    "type": "PaymentGatewayError",
    "message": "Card declined",
    "code": "card_declined"
  }
}
```

Add context fields relevant to the operation — do not embed them in the message string:

```python
# WRONG
logger.error(f"User {user_id} failed to authenticate from IP {ip_address}")

# CORRECT
logger.error(
    "User authentication failed",
    extra={"user_id": user_id, "ip_address": ip_address}
)
```

### What must NEVER appear in logs

**Never log sensitive data.** No exceptions.

| Never log                     | Why                               |
| ----------------------------- | --------------------------------- |
| Passwords (in any form)       | Obvious                           |
| API keys or tokens            | Instantly compromises the service |
| Full credit card numbers      | PCI-DSS violation                 |
| Social security / national ID | Legal/regulatory violation        |
| Session tokens or JWTs        | Allows session hijacking          |
| Raw request bodies            | May contain any of the above      |
| PII without masking           | GDPR/CCPA violation               |

If you must log a sensitive identifier for debugging, **truncate or mask** it:

```python
# Mask all but last 4 digits
masked_card = f"****{card_number[-4:]}"

# Truncate a token
masked_token = f"{token[:8]}..."
```

### Recommended libraries

Use a structured logger, not the standard print/console functions:

| Stack   | Recommended library                                             |
| ------- | --------------------------------------------------------------- |
| Python  | `structlog` (preferred) or stdlib `logging` with JSON formatter |
| Node.js | `pino` (preferred) or `winston`                                 |
| Go      | `slog` (stdlib, Go 1.21+) or `zap`                              |
| Rust    | `tracing` with `tracing-subscriber`                             |
| Ruby    | `semantic_logger` or Rails `logger` with JSON formatter         |

### Request tracing

Every inbound request must generate a **trace/correlation ID** that is:

1. Generated at the entry point (middleware or handler)
2. Attached to every log line emitted during that request's lifecycle
3. Returned to the caller in a response header (`X-Request-Id` or `X-Trace-Id`)

This makes it possible to find all log lines for a single request across a distributed system.

### Log rotation and retention

- Never write unbounded log files — configure rotation (by size or time)
- Retain production logs for at least 30 days
- Ship logs to a central store (CloudWatch, Datadog, Loki, etc.) — do not rely on local disk
- Local log files are transient; `.gitignore` all `*.log` files

### Rules

- **Never use `print()` / `console.log()` for application logging** — use the structured logger
- **Never log sensitive data** — rotate secrets immediately if they appear in logs
- **Every ERROR log must include the exception type and message** — not just a user-facing string
- **Log at the right level** — if everything is `ERROR`, nothing is
