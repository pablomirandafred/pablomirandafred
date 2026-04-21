# CLAUDE.md

Guidance for Claude Code and other AI assistants working in this repository.

## Repository status

This repository (`pablomirandafred/pablomirandafred`) is currently **empty** — there is no source code, build configuration, or prior commit history. This document will need to be revised as the project takes shape.

When adding the first meaningful code or configuration, update the sections below (Structure, Build & run, Testing, Conventions) to reflect reality. Do not let this file drift from the codebase.

## Structure

_No source files exist yet._ Once code is added, document the top-level layout here — e.g. `src/`, `tests/`, package entry points, and any generated or vendored directories AI assistants should avoid editing.

## Build & run

_No build system is configured yet._ When tooling is introduced (package.json, pyproject.toml, Cargo.toml, Makefile, etc.), record the canonical commands here:

- Install dependencies: _TBD_
- Run locally: _TBD_
- Build for production: _TBD_

## Testing

_No tests exist yet._ When a test framework is chosen, document:

- How to run the full suite
- How to run a single test file or case
- Any linters or type checkers that must pass before committing

## Conventions

Until project-specific conventions are established, follow these defaults:

- **Prefer editing existing files** over creating new ones.
- **Do not create documentation files** (READMEs, design docs) unless explicitly requested.
- **No unsolicited comments.** Only add a comment when the *why* is non-obvious.
- **No speculative abstractions.** Build for the current requirement, not imagined future ones.
- **No backwards-compatibility shims** for code that has no users yet.

## Git workflow

- Default development branch for in-progress Claude work: as specified in the task prompt (e.g. `claude/add-claude-documentation-KGXLq`).
- Create the branch locally if it does not exist.
- Commit with clear, descriptive messages focused on *why*, not *what*.
- Push with `git push -u origin <branch-name>`.
- **Never** push to a different branch without explicit permission.
- **Never** open a pull request unless the user asks for one.

## GitHub integration

- Use the `mcp__github__*` tools for all GitHub interactions. The `gh` CLI is not available.
- Tool access is scoped to `pablomirandafred/pablomirandafred` only.
- Be frugal with PR and issue comments — post only when a reply is genuinely needed.

## Updating this file

When the codebase grows, replace the placeholder sections above with concrete details. Keep entries short and actionable — this file exists to orient an assistant quickly, not to serve as a full manual.
