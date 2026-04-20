---
description: "Create a new Architecture Decision Record (ADR) documenting a significant technical decision, the options considered, and the consequences."
---

# New Architecture Decision Record

You are writing an ADR. Follow the structure below exactly. Ask for any missing information before writing.

## Inputs required

1. **Title** — short description of the decision (e.g. "Use PostgreSQL as primary database")
2. **Context** — what problem or situation is being addressed
3. **Options considered** — at least two (the chosen option and at least one alternative)
4. **Decision** — which option was chosen and why
5. **Consequences** — positive outcomes, trade-offs, and risks

---

## Step 1 — Determine the sequence number

Check `.context/adr/` for existing ADRs and use the next number in sequence:

```sh
ls .context/adr/ | sort | tail -1
```

If `.context/adr/` does not exist, create it and start at `0001`.

---

## Step 2 — Write the ADR file

Create `.context/adr/<XXXX>-<kebab-title>.md` using this template:

```markdown
# ADR-<XXXX>: <Title>

**Date**: <today's date, YYYY-MM-DD>
**Status**: Accepted
**Deciders**: <names or roles of people involved in the decision>

---

## Context

<Describe the situation, problem, or constraint that required a decision.
Include any relevant technical, business, regulatory, or team constraints.>

## Options Considered

### Option A: <Name>

- **Pros**: <list>
- **Cons**: <list>

### Option B: <Name>

- **Pros**: <list>
- **Cons**: <list>

<!-- Add more options as needed -->

## Decision

**We will use <Option X> because <primary reason>.**

<Additional rationale — why this option over the alternatives.>

## Consequences

### Positive

- <Benefit 1>
- <Benefit 2>

### Negative / Trade-offs

- <Trade-off 1>
- <Trade-off 2>

### Risks

- <Risk 1 and how it will be mitigated>

## References

- <Links to relevant documentation, issues, PRs, or related ADRs>
```

---

## Step 3 — Update `decisions.md`

Append a summary entry to `.context/decisions.md`:

```markdown
## <YYYY-MM-DD> — ADR-<XXXX>: <Title>

**Decision**: <One-sentence summary of what was decided>.  
**See**: `.context/adr/<XXXX>-<kebab-title>.md`
```

---

## Step 4 — Confirm

Report back:

- The ADR file path created
- The sequence number assigned
- The one-sentence summary added to `decisions.md`
