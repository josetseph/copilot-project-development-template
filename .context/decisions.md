# Decisions

Append-only. Never modify or delete past entries — only add new ones at the bottom.

---

## 2026-04-09 — Use `.context/` as documentation directory name

**Decision**: Name the living docs directory `.context/` (hidden directory).  
**Alternatives considered**: `docs/`, `context/`, `codebase/`  
**Rationale**: Hidden directory keeps the project root clean; name clearly signals its purpose to any agent reading it.

---

## 2026-04-09 — `context-updater` is subagent-only

**Decision**: `context-updater` is not user-invocable from the agent picker.  
**Rationale**: Updates should be automatic post-implementation, not manually triggered. Keeps the workflow disciplined and consistent.

---

## 2026-04-11 — `code-reviewer` runs before docs, not after

**Decision**: Review happens between implementation and the context-updater/docs-updater steps.  
**Rationale**: Documenting a broken or inconsistent state creates false source-of-truth. Review gates documentation.

---

## 2026-04-11 — `code-reviewer` is user-invocable + subagent

**Decision**: Like `log-inspector`, `code-reviewer` is both user-invocable and a subagent.  
**Rationale**: Users often want to trigger a review manually ("review what we just built") without doing a full implementation cycle.

---

## 2026-04-11 — Formatting is auto-applied; linting is report-only

**Decision**: `code-reviewer` auto-applies formatting fixes (black, prettier, gofmt) but only reports lint issues without fixing them.  
**Rationale**: Formatting is deterministic and safe to auto-apply. Lint fixes may require judgment and could change logic.

---

## 2026-04-11 — Test failures hard-block the docs step

**Decision**: If tests fail during review, the reviewer halts and marks FAIL. context-updater and docs-updater must not run until tests pass.  
**Rationale**: A failing test suite means the implementation is broken. Documenting a broken state is worse than no documentation.

**Decision**: Past entries in `decisions.md` are never modified or deleted.  
**Rationale**: Preserves the full decision trail for future context recovery and debugging of past reasoning.

---

## 2026-04-09 — `log-inspector` is user-invocable + subagent

**Decision**: Unlike other agents, `log-inspector` is both user-invocable (accessible as `/log-inspector`) and available as a subagent.  
**Rationale**: Log inspection is often triggered directly by the user ("check the logs") as well as being delegated by the main agent.

---

## 2026-04-09 — `docs-updater` is subagent-only

**Decision**: `docs-updater` is not user-invocable from the agent picker.  
**Rationale**: Human doc updates should be automatic post-implementation. Manual invocation would bypass the disciplined workflow.

---

## 2026-04-09 — Gitignored file verification as always-on instruction (not a prompt)

**Decision**: The rule to verify file existence before declaring absence is an always-on `.instructions.md`, not a prompt template.  
**Rationale**: This is a universal behavioral constraint that must apply in every session, not an on-demand task the user has to remember to invoke.

---

## 2026-04-09 — Python venv handling as always-on instruction (not a prompt)

**Decision**: The venv discovery and activation rules are an always-on `.instructions.md`.  
**Rationale**: Same as above — a behavioral constraint that must be automatic, not triggered manually.

---

## 2026-04-16 — `pr-comment-addresser` is user-invocable only (not a subagent)

**Decision**: `pr-comment-addresser` is user-invocable but is not used as a subagent by the main implementation workflow.  
**Rationale**: Addressing PR comments is a distinct task initiated directly by the user, not a step triggered automatically after implementation. Keeping it user-invocable-only prevents it from being incorrectly wired into the post-implementation chain.

---

## 2026-04-20 — `planner` is a subagent only (not user-invocable)

**Decision**: `planner` is invoked as a subagent in the mandatory workflow (after `context-reader`) and is not directly user-invocable.  
**Rationale**: Planning is a workflow step, not a user-facing command. The user interacts with the plan by reviewing its output before confirming implementation — but triggering the planner directly bypasses the context-reader step it depends on. Keeping it subagent-only enforces the correct sequence: context-reader → planner → implementation.
