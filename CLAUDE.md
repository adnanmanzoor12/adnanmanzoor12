# CLAUDE.md — Project Memory

This file is loaded automatically by Claude Code at the start of every session.
It defines conventions, constraints, and workflow expectations for this repository.

## First Steps (Always)

Before proposing or making any changes, read:
1. This file completely
2. `README.md` (if present)
3. Any relevant config files (`package.json`, `pyproject.toml`, etc.)

Then summarize the project conventions you will follow before touching any code.

## Core Principles

- **Minimal footprint**: Only change what is explicitly requested. No drive-by refactors.
- **Explain before editing**: For any non-trivial change, state the likely cause and proposed fix first.
- **Reversibility first**: Prefer reversible actions. Flag destructive ones before running them.
- **No hallucinated APIs**: If unsure whether a library API exists, use Context7 MCP to verify against live docs.

## Workflow

### Before Writing Code
- Confirm the task scope in one sentence.
- Identify which files will be touched.
- State any assumptions about existing behavior.

### While Writing Code
- Match the style of surrounding code exactly (indentation, naming, imports).
- No comments unless the WHY is non-obvious.
- No new abstractions unless the task explicitly requires them.
- No extra error handling for scenarios that can't happen.

### After Writing Code
- Run the project's own lint/test commands before declaring done.
- If tests fail, fix them — do not skip or comment them out.
- Summarize what changed and why in one or two sentences.

## Commands

Define your project's standard commands here so Claude always uses the right ones:

```bash
# Install dependencies
# npm install | pip install -e ".[dev]" | cargo build

# Run tests
# npm test | pytest | cargo test

# Lint
# npm run lint | ruff check . | cargo clippy

# Build
# npm run build | python -m build | cargo build --release
```

> Update this section with your actual commands.

## Architecture Notes

> Describe your project structure, key modules, and any non-obvious design decisions here.
> Example:
> - `src/api/` — HTTP handlers, no business logic
> - `src/core/` — pure functions, no I/O
> - `src/db/` — all database access, returns domain types

## Conventions

- **Branch naming**: `feat/`, `fix/`, `chore/` prefixes
- **Commit style**: imperative mood, 72-char subject line, no period
- **File naming**: match the existing convention in each directory
- **Imports**: absolute over relative where possible

## What Claude Should Never Do

- Force-push to `main` or `master`
- Delete files or branches without explicit confirmation
- Commit secrets, `.env` files, or credentials
- Skip pre-commit hooks (`--no-verify`)
- Amend published commits
- Add features beyond what was requested

## MCP Servers in Use

| Server   | Purpose                              |
|----------|--------------------------------------|
| Context7 | Live, version-specific documentation |

When working with any library, prefer fetching docs via Context7 over relying on
training data, especially for APIs that change frequently.

## Loop / Iteration Tasks

When asked to iterate until a condition is met (e.g., "make all tests pass"):
1. Run the check command.
2. Read the failure output carefully.
3. Fix the root cause — not just the symptom.
4. Re-run. Repeat up to the stated max iterations.
5. If still failing after max iterations, report the blocker clearly.
