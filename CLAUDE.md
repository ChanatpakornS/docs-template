# CLAUDE.md

Operating instructions for every AI agent working in this repository. This file
is canonical, and Claude Code reads it directly. Entry points for other tools
point here instead of restating anything, so the rules exist once.

Host environment: Linux, macOS, or WSL. Assume a POSIX shell.

## What this repository is

A template. It carries shared agent rules and agent memory, and no application
code. `src/` is empty on purpose; the project built on this template fills it.

## Directory contract

| Path | Holds | You may |
|------|-------|---------|
| `.claude/settings.json` | Claude Code project settings | change by decision only |
| `docs/agent-memory/` | Shared memory: status, decisions, lasting facts | edit, follow its rules |
| `docs/roadmap.md` | Order of work | edit |
| `docs/discussions/` | Dated reasoning, findings, and source notes | add, edit |
| `docs/superpowers/` | Dated designs and plans | add, edit |
| `src/` | Project source code | add, edit |

## Agent memory

`docs/agent-memory/` is the shared memory of every agent and session. Its rules
are in [`docs/agent-memory/README.md`](docs/agent-memory/README.md); read them
before you write there.

- **Start:** read `docs/agent-memory/index.md` and `docs/agent-memory/status.md`.
- **Work:** record decisions and lasting facts as short summaries, each with its
  source.
- **Finish:** if you changed the project or learned something lasting, update
  `status.md` and append a line to `log.md`.

Memory belongs in these files, not in a tool's private memory, so that every
agent can read it. [`docs/README.md`](docs/README.md) maps the rest of `docs/`.

## One session by default

Do the work in the current session. Do not spawn a specialist or subagent
because a task matches its description. Spawn only when:

- the user asks for it, or
- the work cannot fit in one session. State the reason and ask first.

## Tool entry points

Agents look for their instructions under different filenames. Every one of them
must resolve to this file.

| Tool | Entry point | Wiring |
|------|-------------|--------|
| Claude Code | CLAUDE.md | reads this file directly |
| Codex CLI, Jules, Zed, recent Cursor | AGENTS.md | needs a pointer |
| Gemini CLI | GEMINI.md | needs a pointer |
| GitHub Copilot | .github/copilot-instructions.md | needs a pointer |
| Aider | CONVENTIONS.md | needs a pointer |

Entry-point names change between releases. Verify the one your tool uses before
trusting this table.

A pointer is a symlink, so the content cannot drift:

```sh
ln -s CLAUDE.md GEMINI.md
mkdir -p .github && ln -s ../CLAUDE.md .github/copilot-instructions.md
```

Where symlinks are unavailable, write a one-line file that says to read
`CLAUDE.md`, and never put rules in it.

## Adding a tool to the harness

1. Find the filename that tool reads.
2. Point it at this file by symlink, or by a one-line pointer.
3. Put tool-specific setup in that tool's own config. This file stays
   tool-agnostic.
