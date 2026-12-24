# CLAUDE.md

Operating instructions for every AI agent working in this repository. This file
is canonical, and Claude Code reads it directly. Entry points for other tools
point here instead of restating anything, so the rules exist once.

Host environment: Linux, macOS, or WSL. Assume a POSIX shell.

## What this repository is

A template. It carries the harness — an agent instruction layer and
shared agent memory — and no application code. `src/` is empty on purpose;
the project built on this template fills it.

The harness lives under `.claude/` so that Claude Code registers its agents,
skills, hooks, and settings with no extra wiring. Nothing inside is
Claude-only: every file is plain Markdown that any agent can read, and the
paths below are the contract for all of them.

## Directory contract

| Path | Holds | You may |
|------|-------|---------|
| `.claude/skills/` | Language and domain standards, loaded on demand | add, edit |
| `.claude/agents/` | Optional role definitions | add, edit |
| `.claude/schema/` | Templates for documents you write | change by decision only |
| `.claude/hooks/` | Scripts that enforce this file | change by decision only |
| `.claude/settings.json` | Which hook runs on which tool | change by decision only |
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
because a task matches a role. Spawn only when:

- the user asks for it, or
- the work cannot fit in one session. State the reason and ask first.

## Capabilities layer

Before editing a file, load the standards for its type and follow them:

| File pattern | Load this context |
|--------------|-------------------|
| `*.go` | `.claude/skills/go-standards/SKILL.md` |

Rules:

- Load a skill file the first time a task touches a matching file, and keep it
  in mind for every later edit to that file type in the same task.
- A task spanning several file types loads every matching skill.
- No matching row means no standards file exists yet. Proceed on general best
  practice and say in your reply that a skill file is missing.
- Add a file type by writing `.claude/skills/<name>-standards/SKILL.md` and
  adding a row above. The table is the configuration.
- A skill file opens with YAML frontmatter carrying `name` and `description`,
  then the standards themselves. The frontmatter is what lets Claude Code
  register the skill and invoke it by name; the table is what gets it loaded
  before an edit. Both read the same file.

Two ways the table gets loaded:

- **Claude Code** runs `.claude/hooks/enforce_ai_skills.py` before every `Edit`
  and `Write`. It matches the target filename against the rows and injects the
  skill file as context, once per session per skill. It never blocks a call.
- **Every other agent** has no such hook. Read the matching skill file yourself
  before your first edit. This is your responsibility, not the harness's.

The hook finds rows with a regular expression that matches any table row whose
first two cells are both wrapped in backticks. Keep that shape exclusive to the
table above. Elsewhere in this file, never backtick two adjacent cells, or the
hook will read that row as a skill mapping.

## Optional roles

`.claude/agents/` holds role definitions. Treat them as checklists: when one
helps, read it and follow it yourself in the current session.

| Role | Use it for | Definition |
|------|------------|------------|
| code-onboarding | Explaining what unfamiliar code does and why it exists | `.claude/agents/code-onboarding.md` |
| code-improver | Reviewing code that works and proposing concrete improvements | `.claude/agents/code-improver.md` |
| sql-tester | Writing SQL setup, fixture, verification, and teardown scripts | `.claude/agents/sql-tester.md` |

Each definition states its input, procedure, output format, refusals, and stop
condition. Follow all five. The refusals are the point — a role that reviews
code does not edit it, and a role that writes SQL does not run it.

When spawning is allowed under "One session by default", Claude Code can
dispatch these by name. For another tool that supports delegation, pass the
definition's body as the subagent's instructions.

Add a role by writing `.claude/agents/<name>.md` in the same shape and adding a row
above.

## Document templates

`.claude/schema/docs/` holds the shape of the planning documents this project
writes: story, feature, task, and review, numbered in the order they are
produced. Read the matching template before writing one of those documents and
follow its headings. A template that is still empty carries no requirements —
write the document on general best practice and say which template was blank.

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
3. If the tool can run something before an edit, wire it to the capabilities
   table the way `.claude/hooks/enforce_ai_skills.py` does. If it cannot, the
   tool loads skills by hand and nothing else changes.
4. Keep the shared rules tool-agnostic. Claude Code notes go in the last
   section of this file; other tools keep their setup in their own config.

## Claude Code specifics

- `.claude/settings.json` registers a `PreToolUse` hook on `Edit` and `Write`.
  `.claude/hooks/enforce_ai_skills.py` reads the capabilities table in
  this file, matches the target filename, and injects the matching standards
  file into context — once per session per skill, then a short reminder. It
  never blocks a call, and a missing skill file only produces a warning.
- The hook fires on `Edit` and `Write` only. Editing a file through `Bash`
  bypasses it, so load the skill yourself when you do that.
- Role definitions live in `.claude/agents/`, so they register as subagents:
  `code-onboarding`, `code-improver`, `sql-tester`. Registration is not a reason
  to dispatch them; follow "One session by default" above. When you do
  dispatch one, do not override its refusals from the call site.
- Skills live in `.claude/skills/<name>/SKILL.md` and register under their
  frontmatter `name`, so `go-standards` is invocable with the `Skill` tool. You
  rarely need to invoke it — the hook already injects it on the first `.go`
  edit of a session.
