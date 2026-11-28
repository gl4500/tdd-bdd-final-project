# AGENTS.md: tdd-bdd-final-project

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A Flask product service on Postgres, built from the Coursera/IBM TDD/BDD final-project template, with behave BDD features.

## Scope
- Work only inside this repository.
- Course or lab material: keep changes within the exercise; don't restructure the template.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | Python 3.9 (Dockerfile `python:3.9-slim`) | The dev container uses an older Python |
| Dependencies | `requirements.txt` (exact pins) | No lock file |
| Tests | `make tests` (nose, `setup.cfg`); BDD `behave` (Selenium, `features/`) | Verify an authorized disposable Postgres database selected by DATABASE_URI; tests delete Product rows. BDD needs an isolated app/browser session. `make db` alone does not establish isolation |
| Lint / SAST | `make lint` (flake8, pylint) |  |
| Hooks | none |  |
| CI | none |  |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- `bin/setup.sh` changes the machine (sudo apt, default python3, `~/.bashrc`). Don't run it without operator authorization.
- Before unit/BDD tests, verify DATABASE_URI and the app endpoint select isolated authorized test resources, never shared/live data. `make db` / `make dbrm` use fixed names/port/volume; verify ownership before starting or removing anything and do not remove pre-existing containers or volumes.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md`, `Makefile`, `features/`.
