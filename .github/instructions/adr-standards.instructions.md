---
applyTo: "**"
---

## Architecture Decision Records (ADRs)

An ADR documents a significant architectural or design decision: what was decided, the context that drove it, the options considered, and the consequences. They are the long-form complement to `decisions.md`.

### When to write an ADR

Write an ADR for any decision that is:

- **Hard to reverse** — switching databases, changing auth strategy, adopting a new framework
- **Affects multiple components** — a new shared pattern, API contract, or data model
- **Not obvious from the code** — future developers would ask "why is it done this way?"
- **Rejected alternatives matter** — understanding why option B was not chosen is as important as knowing option A was

Do NOT write an ADR for: naming a variable, picking a color, routine dependency updates, or anything reversible in under an hour.

### Where ADRs live

Store ADRs in `.context/adr/` within the project:

```
.context/
  adr/
    0001-use-postgresql.md
    0002-adopt-jwt-authentication.md
    0003-switch-to-event-driven-messaging.md
```

- File naming: `<4-digit-sequence>-<brief-kebab-title>.md`
- Sequence numbers never get reused — even if an ADR is superseded, its file stays
- ADRs are **immutable** once accepted — edit only the `Status` field to mark supersession

### ADR Status lifecycle

```
Proposed → Accepted → Superseded by ADR-XXXX
                    → Deprecated
```

- **Proposed**: under discussion
- **Accepted**: decision is final and in effect
- **Superseded**: replaced by a newer ADR (link to it)
- **Deprecated**: no longer applicable (e.g. the component was removed)

### ADR template

```markdown
# ADR-XXXX: <Title>

**Date**: YYYY-MM-DD  
**Status**: Proposed | Accepted | Superseded by ADR-XXXX | Deprecated  
**Deciders**: <names or roles>

---

## Context

What is the situation or problem that requires a decision?
What constraints exist (technical, regulatory, team, timeline)?

## Options Considered

### Option A: <Name>

- **Pros**: ...
- **Cons**: ...

### Option B: <Name>

- **Pros**: ...
- **Cons**: ...

## Decision

**We will use Option X because ...**

State the decision clearly in one sentence. Follow with rationale.

## Consequences

### Positive

- ...

### Negative / Trade-offs

- ...

### Risks

- ...

## References

- Link to relevant docs, issues, PRs, or prior ADRs
```

### Integration with `decisions.md`

`decisions.md` is the **quick-reference log** — a one-line summary per decision.  
ADRs are the **full record** — the complete context and reasoning.

When writing an ADR, also add a summary line to `.context/decisions.md`:

```markdown
## YYYY-MM-DD — ADR-XXXX: <Title>

Decision: <one sentence>.  
See: `.context/adr/XXXX-<title>.md`
```

### Rule

**Significant architectural decisions must be documented as ADRs before or immediately after implementation — not retroactively months later.** If you are implementing something that meets the criteria above and no ADR exists, write one first.
