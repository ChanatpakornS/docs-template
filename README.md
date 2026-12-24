# docs-template

A template repository carrying a reusable AI development environment: shared
agent rules and agent memory. It ships no application code — `src/` is left
empty for whatever you build on top.

Target environment: Linux, macOS, or WSL.

## Layout

| Path | Role |
|------|------|
| `CLAUDE.md` | Canonical instructions for every agent — the only copy of the rules |
| `.claude/settings.json` | Claude Code project settings; empty by default |
| `docs/agent-memory/` | Shared memory: status, decisions, environment facts |
| `docs/roadmap.md` | Order of work |
| `docs/discussions/` | Dated reasoning, findings, and source notes |
| `docs/superpowers/` | Dated designs and plans |
| `src/` | Project source code |

## Agent memory

`docs/agent-memory/` lets a new session continue the work without a handover.
The full rules are in `docs/agent-memory/README.md`. In short:

1. A session starts by reading `index.md` and `status.md`.
2. It records decisions and lasting facts as short summaries, each linked to its
   source in `docs/discussions/`, `docs/superpowers/`, the code, or git history.
3. It updates `status.md` before it finishes.

One session does the work by default. An agent spawns specialists only when the
user asks, or when the work cannot fit in one session and the user agrees.

## Using this template

1. Copy the repository and reset its git history.
2. Rewrite this README for your project.
3. Add your stack's rules and commands to `CLAUDE.md`.
4. Point your other agents at `CLAUDE.md`. It lists the entry-point filename
   each tool reads and the symlink that wires it up.
5. Delete this template's own design and plan from `docs/superpowers/`, then
   fill in `docs/roadmap.md`. The memory pages ship blank.
6. Build in `src/`.

## Requirements

An agent that reads `CLAUDE.md`, directly or through a pointer.
