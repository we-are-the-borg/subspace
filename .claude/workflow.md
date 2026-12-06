<!-- profile_version: 2 -->
# Workflow profile

## Repo

GitHub `we-are-the-borg/subspace`. Everything is English: code, comments, docs, issues, plans, PR texts.

## Read first

- `tasks/lessons.md` and `tasks/todo.md` in `$main_repo_path`, if present. `tasks/` is git-ignored, so ticket worktrees don't have it. If the ticket is part of a plan there, that plan's order and decisions apply.
- `docs/contract.md`: the sections the ticket touches. It is the interface to the consumer apps (The Collective, Unimatrix Zero).
- `docs/model.md`: if the ticket touches mapping documents (`model/`) or target fields.
- `docs/events/<source>.md`: if the ticket touches subscribed events.
- `fixtures/<source>/<version>/README.md`: the captures the ticket relies on.

## Open questions

`on`. Subspace issues name the section `## Open` or `## Open questions`, and often write plain bullets instead of checkboxes: any item there that isn't ticked or answered is open. Unticked proposal items that say "decide" or "discuss" are open questions too.

## Plan

- **Entry points** in the sources only: `core/`, `schema/`, `model/`. Never point at the copies under `adapters/*/scripts|schema|model/`; `tools/sync.sh` writes them.
- **Decomposition:** contract text and the code that implements it go into the same task or into dependent tasks, never into independent ones.
- **Captures:** which real payloads prove the behavior (`fixtures/<source>/<version>/`)? Claude Code: an implementer may capture with `tools/hook-capture/claude-code/drive-session-runs.py` and add runs there. Codex, Antigravity and other sources: the maintainer starts the captures; if one is missing, say so, never invent it.
- **Contract impact:** does the ticket change `docs/contract.md`, a schema or a mapping document? If so: does it touch `v` (contract §9)? Is it `feat(contract)`, and is it breaking (`!`)? What must The Collective and Unimatrix Zero know or verify? A contract decision is the maintainer's; if the ticket doesn't settle it, it is an open question.
- **Release impact:** which adapters release, and as patch, minor or major? Only commits that touch `adapters/<source>/` (including the synced copies) release that adapter; a change to `core/` or to the shared `schema/*.json` releases every adapter; mapping drift needs its `revision` bumped and the version in `observed`.
- **Manual check** here means a **consumer check**: a check in the consumer apps or on a real install (`tools/e2e/`), with what to look for.
- **Decisions** live in `AGENTS.md`, `docs/contract.md` and the plan in `$main_repo_path/tasks/todo.md`.

## Branch and worktree

Plugin defaults (worktree under `~/.worktrees/subspace/`, branch `ticket/<nr>-<slug>`, no upstream).

## Models

- Sonnet: docs that only restate a decided change, tests for already specified behavior, curating a capture into `fixtures/` by an exact recipe, entering texts.
- Opus `medium`: ordinary logic outside the core paths.
- Opus `high` (core paths): `core/spool.sh` (POSIX portability, never steer, speed), the contract and the schemas, mapping documents and golden files, correlation rules, capture drivers, the release and dist workflow, anything that touches how a consumer app sees the data.

## Review

- Judge the deliverable: contract, schemas, mapping, fixtures, docs. Capture drivers must meet the baseline (check the screen before typing, never press Enter on an update offer, abort on unknown screens); further driver hardening a reviewer suggests goes into the report as `LEFT_OUT`, not into another fix round. Ask before a round that only touches capture tooling.

## Commit and PR

Plugin defaults (commit per task, push and PR after `ship`, never merge), with these deltas:

- **No attribution** in commit messages or PR bodies: no `Co-Authored-By`, `Claude-Session` or "Generated with" lines.
- **PR title:** `feat(contract): …` for changes the apps must know about, `!` for breaking. It becomes the squash commit and drives release-please: the PR body says which adapters it releases and how.
- **PR body:** the contract impact; the consumer check as checkboxes; `Refs #<nr>` instead of `Closes #<nr>` if parts of the issue stay open (e.g. captures the maintainer still has to make).
- If the ticket is part of a plan in `$main_repo_path/tasks/todo.md`, tick it there yourself (implementers never write to `main_repo_path`).

## Report

The consumer check the maintainer still has to do.

## Implementer

- Verification chain: **Verification** in `AGENTS.md`; run what applies to the touched parts, the full list once at the end.
- `tests/spool.test.sh` runs the shipped copy in `adapters/claude-code/scripts/`: run `sh tools/sync.sh` before it.
- Single checks: `sh tests/spool.test.sh` (also with `SPOOL_SH=dash`), `python3 tests/model.test.py` for mapping documents and golden files (`fixtures/<source>/<version>/<run>/expected/`), `python3 tests/<source>-adapter.test.py` and `python3 tests/<source>-capture.test.py` where they exist.
- Payload behavior is backed by real captures in `fixtures/`, never by guessed formats. A capture you need that only the maintainer can make (see `## Plan`) goes under `DEVIATIONS`.
- `MANUAL_CHECK` is what the maintainer should verify in the consumer apps or on a real install (`tools/e2e/`).

## Reviewer

- Verification chain: every line under **Verification** in `AGENTS.md` that applies to the touched parts. For a change to the hook, also run it under `dash`, feed it a real fixture to see the file it writes, and check for locale-dependent ranges; the speed test in `tests/spool.test.sh` must still pass.
- Commands you run may only write to temporary folders (`mktemp -d`) and to the adapter copies `sh tools/sync.sh` rewrites. If the sync changes any copy, the copies were stale: that is a finding.
- Tests must be backed by real captures in `fixtures/`, not by hand-made JSON alone. Read new fixtures yourself for personal data; the privacy test doesn't catch names.
- No contradiction of `AGENTS.md`, the contract or the plan in `$main_repo_path/tasks/todo.md`.
