# docs-template

A template repository carrying a reusable AI development environment: an
on-demand capabilities layer and shared agent memory. It ships no
application code — `src/` is left empty for whatever you build on top.

Target environment: Linux, macOS, or WSL.

## Layout

| Path | Role |
|------|------|
| `CLAUDE.md` | Canonical instructions for every agent — the only copy of the rules |
| `.claude/skills/` | Language standards as registered skills, loaded on demand |
| `.claude/agents/` | Optional role definitions, registered as subagents |
| `.claude/schema/docs/` | Templates for story, feature, task, and review documents |
| `.claude/settings.json` | Wires the capabilities hook to `Edit` and `Write` |
| `.claude/hooks/enforce_ai_skills.py` | Injects the matching standards file before an edit |
| `docs/agent-memory/` | Shared memory: status, decisions, environment facts |
| `docs/roadmap.md` | Order of work |
| `docs/discussions/` | Dated reasoning, findings, and source notes |
| `docs/superpowers/` | Dated designs and plans |
| `src/` | Project source code |

## Capabilities layer

`CLAUDE.md` carries a table mapping a filename glob to the standards file an
agent must load before editing that kind of file:

| File pattern | Load this context |
|--------------|-------------------|
| `*.go` | `.claude/skills/go-standards/SKILL.md` |

`.claude/hooks/enforce_ai_skills.py` enforces the table instead of trusting
the agent to remember it. On every `Edit` or `Write`, the hook:

1. Parses the pattern/skill rows out of `CLAUDE.md`.
2. Matches the target filename against each glob, first row wins.
3. Injects that skill file's full text as additional context — once per
   session per skill, then a short reminder for later edits.

The hook never blocks a tool call. A file type with no matching row passes
silently; a row pointing at a missing skill file yields a warning and the
edit proceeds on general best practice.

Add a language by writing `.claude/skills/<lang>-standards/SKILL.md` and adding
a row to the table in `CLAUDE.md`. The hook needs no change — the table is the
configuration. A skill file carries YAML frontmatter with `name` and
`description`, which is what makes it invocable by name as well as
hook-injected. `go-standards` ships as the worked example: formatting, naming,
pass-by-reference rules, error wrapping, context, concurrency, and table-driven
tests.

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
3. Put the standards for your languages in `.claude/skills/` and update the
   `CLAUDE.md` table to match.
4. Point your other agents at `CLAUDE.md`. It lists the entry-point filename
   each tool reads and the symlink that wires it up.
5. Delete this template's own design and plan from `docs/superpowers/`, then
   fill in `docs/roadmap.md`. The memory pages ship blank.
6. Build in `src/`.

## Requirements

- `python3` on `PATH`, for the capabilities hook.
- An agent that reads `CLAUDE.md`, directly or through a pointer. The hook itself is Claude
  Code specific; the rest of the pattern is portable, and every file under
  `.claude/` is plain Markdown that any agent can read.
