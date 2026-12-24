# Agent memory documentation layout: design

Status: approved by the user, 2026-12-24.

## Intent

Bring the documentation structure that grew in an earlier project into this
template, with agent memory as the core. A new session should be able to pick up
the work by reading a few short pages.

## Goals

- One home per fact: `docs/agent-memory/` replaces the raw/wiki pipeline.
- Any AI tool follows the memory rules, because they are reached from `CLAUDE.md`.
- One session does the work by default.

## Non-goals

- No application code or stack choice. `src/` stays stack-neutral.
- No `Makefile`, scripts, git hooks, CI, or team roles.
- No `docs/standards/`. Standards stay in `.claude/skills/`.

## Anti-goals

- Two places to record the same fact.
- Content specific to that project in the template.
- Rules that push an agent to spawn specialists for ordinary work.

## Constraints

- The capabilities table in `CLAUDE.md` keeps its format, and its hook
  keeps working.
- `CLAUDE.md` stays the single, tool-agnostic copy of the rules.

## Approaches

- **A. Memory replaces the wiki (picked by the user).** Biggest change to the
  template, but each fact has one home.
- **B. Memory beside the wiki.** Removes nothing, but the two overlap and drift.
- **C. Memory only.** Smallest, but summaries have no standard source to link to.

## Design

```text
docs/
  README.md          map of docs/
  roadmap.md         blank skeleton
  agent-memory/
    README.md        memory rules
    index.md         read first
    log.md           append-only change log
    decisions.md     what was decided, by whom, source
    status.md        done, open, next
    environment.md   machine and tool facts
  discussions/       dated reasoning, raw source
  superpowers/
    specs/  plans/   dated designs and plans
```

- `docs/raw/`, `docs/wiki/`, and `docs/schema/` are removed. The wiki has no
  concept pages, and git history keeps its log.
- Memory pages are flat. There are no per-role folders or page owners.
- A session reads `index.md` and `status.md` at the start, records decisions and
  lasting facts as it works, and updates `status.md` before it finishes.
- `CLAUDE.md` states the single-session rule: do not spawn a specialist because
  a task matches its role. Spawn only when the user asks, or when the work cannot
  fit in one session; then state the reason and ask first.
- The three existing roles stay as optional checklists the main session can
  follow itself. The rules no longer tell the agent to dispatch them.
- `AGENTS.md` is merged into `CLAUDE.md` and removed (user, 2026-12-24, after the
  first approval). The hook reads its table from `CLAUDE.md`. Tools that look for
  `AGENTS.md` need a pointer.
- `src/.gitkeep` keeps the empty source directory in a fresh clone.
- `README.md` describes the new layout.

## Left to the builder

Exact wording and page headings.
