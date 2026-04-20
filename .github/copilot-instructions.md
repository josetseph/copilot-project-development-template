# Copilot Instructions

This repository is a **coding standards template**. Its purpose is to define and package the conventions, workflows, and rules that should be applied across all projects.

It contains:

- Global coding standards (this file)
- Per-language/framework scoped instructions (`.instructions.md` files)
- Reusable task prompts (`.prompt.md` files)
- Specialized agent modes (`.agent.md` files)
- Deep domain knowledge packages (`SKILL.md` files)

When working in this repo, the goal is always to define, refine, and organize these standards — not to build application code.

## Source of Truth

The `.context/` directory in any codebase using these standards is the **source of truth** for that codebase's current state. It contains living documentation that must stay in sync with the code at all times.

## Mandatory Workflow

Every task follows this two-phase discipline — no exceptions.

### Before planning any implementation:

1. Invoke the `context-reader` subagent with the task description
2. Read its full output before formulating any plan
3. Invoke the `planner` subagent with the task description and context-reader output
4. Review the plan output — resolve any clarifying questions before proceeding
5. The plan must be consistent with existing decisions and architecture documented in `.context/`

### After any significant implementation:

1. Invoke the `code-reviewer` subagent with the implementation summary and the original plan
2. If the result is **FAIL**: fix all issues, then re-run `code-reviewer` before proceeding
3. If the result is **PASS** or **PASS WITH WARNINGS**: proceed
4. Invoke the `context-updater` subagent with a summary of what was implemented
5. Invoke the `docs-updater` subagent with the same summary to keep human-facing docs current
6. Confirm all three have completed before considering the task complete

If `.context/` does not exist in a project yet, create it from the scaffold in this repo before doing anything else.

## Log Investigation

Any task that involves checking logs, debugging via logs, or investigating errors **must** begin by invoking the `log-inspector` agent. Do not attempt to read log files directly. The `log-inspector` agent will find all log files (including gitignored ones), read them comprehensively, cross-reference with source code, and return a structured report. Only after that report is produced should any further action be taken.

## Pull Request Comments

When asked to address comments on a pull request, always invoke the `pr-comment-addresser` agent. Do not read or apply PR comments manually.

The agent will:

1. Fetch unresolved threads via the GitHub PR tool (falling back to `gh` CLI if needed)
2. Validate each suggestion before applying it — comments may be mistaken, outdated, or inconsistent with the codebase
3. Run tests and lint after all changes to verify nothing is broken
4. Report what was applied, what was skipped (with reasons), and what needs clarification

**Never blindly apply a reviewer's suggestion.** If a comment is incorrect or contradicts an established decision, it is skipped and explained in the report.

## Python Projects

Before running any Python command, always check for a virtual environment using `find` (it may not be in the project root — check subdirectories in monorepos), activate it with `source`, and run all subsequent commands in that same session. Never invoke Python or pip via absolute paths into the venv. If no venv is found, stop and ask — do not fall back to system Python.
